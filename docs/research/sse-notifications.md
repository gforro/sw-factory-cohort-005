# Research: server-sent events for in-app notifications in Cadence

Answers [#3](https://github.com/gforro/sw-factory-cohort-005/issues/3), part of the Notifications v1 map (#2). The question: can Cadence push in-app notifications over SSE, what would it take, and how does that compare with polling and refreshing on page load?

## Short answer

Yes, it works under the current stack with no new dependencies. A resource route returns a `Response` wrapping a `ReadableStream` with `Content-Type: text/event-stream`, and `react-router-serve` already flushes such responses chunk by chunk, compression included. The hard part is not the stream but **knowing when to send**. An in-process `EventEmitter` is enough while Cadence runs as one process (ADR 0006). The process-independent option is a cheap server-side poll of SQLite's `PRAGMA data_version`. With more than one process, the emitter silently misses events. Since the SQLite file already pins Cadence to one machine, `data_version` plus a notifications query keeps working across processes on that machine.

Cost: SSE adds one long-lived HTTP/1.1 connection per open tab. Cadence serves HTTP/1.1, where browsers allow about 6 connections per origin. It also brings reconnect and keep-alive handling and proxy configuration. Refreshing on page load (unread count in the layout loader) costs nothing and is the natural baseline. Client polling of a small resource route is the cheap middle ground. **Recommendation:** ship v1 with load-time refresh plus optional `useRevalidator` polling, and treat SSE as a later step that fits the current server without rework.

## Repo facts

- Production server: `npm start` runs `react-router-serve ./build/server/index.js` (`package.json`). It is Express with `compression()`, static files and `morgan`, plus `app.listen(port)`: a single plain-HTTP/1.1 Node process with no clustering (`node_modules/@react-router/serve/dist/cli.js`, v8.3.0).
- Dev server: `react-router dev` (Vite). Its middleware calls `sendResponse` from `@react-router/node` (`node_modules/@react-router/dev/dist/vite.js`, around line 1660).
- Database: one lazily opened `better-sqlite3` connection per process on `data.db`, in WAL mode (`app/db/index.ts`). ADR 0006 says: "Cadence runs as one server process... the app cannot run on more than one machine against the same data."
- Auth: `createCookieSessionStorage` with an `httpOnly`, `sameSite: "lax"`, path `/` cookie named `cadence_session`. `getCurrentUserId(request)` reads it (`app/lib/session.ts`). Existing API routes such as `app/routes/api.video-tracking.ts` follow the "no user, throw 401" pattern.
- There is no notifications table or code yet. `_internal/feature-ideas.md` item 23 lists "In-App Notifications — bell icon with unread count".

## 1. A streaming resource route under React Router 8 + react-router-serve

**Resource route.** "A route becomes a resource route by convention when its module exports a loader or action but does not export a default component", and a loader may return a raw `Response` ([React Router: Resource Routes](https://reactrouter.com/how-to/resource-routes)). Those docs show no `ReadableStream` example, but nothing in the adapter treats a stream body differently from any other body (see below). Clients must hit it with a full request (`EventSource`/`fetch`), not client-side navigation.

Sketch (`app/routes/api.notifications.stream.ts`, registered in `app/routes.ts`):

```ts
export async function loader({ request }: Route.LoaderArgs) {
  const userId = await getCurrentUserId(request);
  if (!userId) return new Response("Unauthorized", { status: 401 }); // EventSource will not retry
  const encoder = new TextEncoder();
  const stream = new ReadableStream({
    start(controller) {
      const send = (s: string) => controller.enqueue(encoder.encode(s));
      send("retry: 10000\n\n");
      const keepAlive = setInterval(() => send(": ping\n\n"), 15_000);
      const unsubscribe = subscribe(userId, (n) => send(`id: ${n.id}\ndata: ${JSON.stringify(n)}\n\n`));
      request.signal.addEventListener("abort", () => {
        clearInterval(keepAlive); unsubscribe(); controller.close();
      });
    },
  });
  return new Response(stream, {
    headers: {
      "Content-Type": "text/event-stream",
      "Cache-Control": "no-cache",
      "X-Accel-Buffering": "no",
    },
  });
}
```

**How the adapter delivers it** (verified in installed source, v8.3.0):

- `@react-router/express` `sendRemixResponse` calls `res.flushHeaders()` when the `Content-Type` matches `text/event-stream`, then pipes the body through `writeReadableStreamToWritable` (`node_modules/@react-router/express/dist/index.js`).
- `writeReadableStreamToWritable` calls `writable.flush()` after every chunk if it exists (`node_modules/@react-router/node/dist/index.js`, around line 121). The `compression` middleware (1.8.2) defines exactly that `res.flush()` (`node_modules/compression/index.js`, line 93). Its default filter does compress `text/event-stream`, because `compressible` matches `^text\/`. The per-chunk flush still pushes each event out promptly. Adding `Cache-Control: no-transform` makes compression skip the response entirely (`shouldTransform`, the same file). That is the safer choice for SSE.
- Client disconnects: `createRemixRequest` wires `res.on("close", () => controller.abort())` into `request.signal`. The loader can therefore use `request.signal`'s `abort` event to clear timers and listeners. Without that cleanup, every closed tab leaks an interval and a subscriber.
- The Vite dev server goes through the same `@react-router/node` `sendResponse`/stream writer, without compression. SSE should behave the same in dev. This was inferred from source, not run.

**Node timeouts do not kill the stream.** `server.requestTimeout` (default 300 s) covers "receiving the entire request from the client". `headersTimeout` covers the request headers. `server.timeout` defaults to `0` (disabled). `keepAliveTimeout` (5 s) only applies "after it has finished writing the last response" ([Node 22 http docs](https://nodejs.org/docs/latest-v22.x/api/http.html)). A long-lived GET response is therefore not cut off by Node defaults. (The local Node is v20.19.6, `@types/node` ^22. These defaults are the same since v18.)

## 2. How the server learns a notification was just written

better-sqlite3 exposes no update, commit or change-notification hook. Its documented `Database` methods are `prepare`, `transaction`, `pragma`, `backup`, `serialize`, `function`, `aggregate`, `table`, `loadExtension`, `exec` and `close` ([better-sqlite3 API docs](https://github.com/WiseLibs/better-sqlite3/blob/master/docs/api.md); this matches `@types/better-sqlite3`). SQLite's own `sqlite3_update_hook` only sees writes made on the same connection anyway. That leaves three options:

| Option | Works with | Latency | Cost |
| --- | --- | --- | --- |
| **In-process `EventEmitter`**: the code that inserts a notification also calls `emitter.emit(userId, row)` | One process only | Instant | Trivial. A write from another process (seed script, a second server, `drizzle-kit`, a cron script) is never seen. |
| **`PRAGMA data_version` poll**: one timer per process (not per connection), every 1–2 s. If the value changed, query `notifications WHERE id > lastSeenId` and fan out to the subscribers in memory | Any number of processes on the same machine/file | ≤ poll interval | One cheap pragma per interval per process. Re-queries on any commit to the DB, not just notification writes. Then filter by max id. |
| **External broker** (Redis pub/sub, Postgres `LISTEN/NOTIFY`) | Multiple machines | Instant | A new service. That contradicts ADR 0006 and only makes sense after moving off SQLite. |

What SQLite says about `data_version`: "two invocations ... from the same connection will be different if changes were committed to the database by any other connection in the interim. The ... value is unchanged for commits made on the same database connection. The behavior ... is the same for all database connections, including database connections in separate processes" ([SQLite PRAGMA docs](https://www.sqlite.org/pragma.html#pragma_data_version)). This has two consequences:

- Because of the "unchanged for commits made on the same connection" rule, writes from the server's own `getSqlite()` connection do **not** bump its own `data_version`. A robust design combines both: emit in-process for its own writes, and poll `data_version` (on the same or a dedicated read connection) for everyone else's. Alternatively, poll on a second, read-only connection, which then sees every commit, including the app's own.
- better-sqlite3 is synchronous, so each poll query runs on the event loop. That is fine for an indexed `id > ?` lookup, but keep it to one timer per process, not one per open stream.

## 3. Reconnects, auth on the stream, proxies and timeouts

**Reconnects** ([WHATWG HTML §9.2 Server-sent events](https://html.spec.whatwg.org/multipage/server-sent-events.html)):

- The browser reconnects automatically after a dropped connection. The default delay is "implementation-defined ... probably in the region of a few seconds". A `retry: <ms>` field overrides it.
- On reconnect the browser sends a `Last-Event-ID` header with the last `id:` it saw. If every event carries the notification's row id, the route can replay `WHERE user_id = ? AND id > Last-Event-ID` and lose nothing across reconnects or deploys.
- A non-200 status or a wrong `Content-Type` makes the browser "fail the connection", and it does not reconnect. A 204 explicitly tells it to stop reconnecting. A 401 for a logged-out user therefore ends the stream for good. The client has to reopen it after login (or after a DevUI user switch).

**Auth.** `EventSource` cannot set custom request headers. Its constructor takes only a URL and `{ withCredentials }` ([MDN EventSource](https://developer.mozilla.org/en-US/docs/Web/API/EventSource)). Cadence's same-origin, `sameSite: lax` session cookie is sent automatically, so `getCurrentUserId(request)` works unchanged. The cookie is read only once, at connect time. After a user switch or logout, the old stream keeps pushing the previous user's notifications until it is closed. The client must close the stream and reopen it on user change. Re-checking the session per event is impossible, because no new request arrives.

**Proxies and timeouts.**

- The spec advises sending "a comment line (one starting with a ':' character) every 15 seconds or so" because legacy proxies drop idle connections. It also warns that "HTTP chunking can have unexpected negative effects on the reliability of this protocol" ([WHATWG](https://html.spec.whatwg.org/multipage/server-sent-events.html)).
- nginx, if put in front: `proxy_buffering` is `on` by default and holds the response back. The `X-Accel-Buffering: no` response header turns it off per response. `proxy_read_timeout` defaults to 60 s between reads, and the 15 s comment ping stays under it ([nginx proxy module](https://nginx.org/en/docs/http/ngx_http_proxy_module.html)).
- Connection limit: "When not used over HTTP/2, SSE suffers from a limitation to the maximum number of open connections ... (6)... per browser + domain". Over HTTP/2 the limit is negotiated, defaulting to 100 streams ([MDN EventSource](https://developer.mozilla.org/en-US/docs/Web/API/EventSource)). `react-router-serve` speaks HTTP/1.1 only. A user with 6 Cadence tabs open would starve every other request, page navigations included, unless an HTTP/2 proxy sits in front, or the stream is shared across tabs (the spec suggests a shared worker; `BroadcastChannel` with leader election is the common alternative).
- `morgan("tiny")` logs a request when it finishes, so stream requests only show up in logs when they close. This is cosmetic.

## 4. What breaks with more than one process

- **In-process emitter:** a notification written by process A never reaches a stream held by process B. Nothing errors; users just miss real-time updates until the next page load.
- **`data_version` poll:** keeps working for several processes or scripts on the same machine sharing `data.db` in WAL mode, because it is defined across processes. Each process runs one poll timer.
- **Several machines:** not possible with today's data layer at all (ADR 0006). SSE would then need a broker, which only makes sense after the move to a networked DB.
- **Deploys and restarts:** every stream drops. Clients reconnect after `retry`, and `Last-Event-ID` replay covers the gap.

## 5. Cost compared with polling and refreshing on page load

| Approach | Freshness | New code | Operational cost |
| --- | --- | --- | --- |
| **Refresh on page load**: unread count in `layout.app.tsx`'s loader | Next navigation or submission (React Router revalidates loaders after actions) | One query in an existing loader | None |
| **Client polling**: `useRevalidator().revalidate()` on an interval, or a fetcher to a small `api/notifications/unread` resource route | Poll interval (e.g. 30–60 s) | A small hook and an optional route | One short request per tab per interval. No long-lived connections, proxy work or reconnect logic. |
| **SSE** | ~instant (emitter) or ≤ 1–2 s (`data_version`) | Stream route, subscriber registry, keep-alive, abort cleanup, `Last-Event-ID` replay, client reconnect/user-switch handling, tab sharing or HTTP/2 | One open connection per tab (6-per-origin cap on HTTP/1.1), proxy buffering/timeouts, harder to test |

For notifications (bell plus unread count), seconds to a minute of delay is usually acceptable. Load-time refresh plus light polling buys most of the value with none of the connection-management risk. SSE stays a later, additive option: the same `notifications` table and `id > ?` query serve all three approaches.

## Open questions / not verified

- Nothing was run. The streaming behaviour comes from reading the installed adapter source, not from a live test. A ten-minute prototype route would confirm that events arrive unbuffered through `compression` in `npm start`.
- Whether Cadence will ever sit behind a proxy or host with its own idle timeouts is unknown. The nginx figures above are only an example.
