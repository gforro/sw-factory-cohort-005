# Which notification platforms fit Cadence, and what would each take over?

Research for [#10](https://github.com/gforro/sw-factory-cohort-005/issues/10), part of the Notifications v1 map (#2). It feeds the build-vs-buy decision in #11. Sources were checked on 2026-12-02. Prices and plan limits change often, so check them again before committing.

Builds on the earlier research: [SSE (#3)](https://github.com/gforro/sw-factory-cohort-005/issues/3), [email (#4)](https://github.com/gforro/sw-factory-cohort-005/issues/4), [Discord (#5)](https://github.com/gforro/sw-factory-cohort-005/issues/5).

## Short answer

- **Four credible platforms:** Knock, Novu, Courier and SuprSend. Each takes over the same core: a per-user in-app feed with a drop-in React inbox and real-time updates over a WebSocket, routing to email (all four support Resend) and chat, templates, user preferences, and batching or digests. MagicBell is a weaker fifth: its free tier is 1,000 deliveries a month.
- **The feed moves out of Cadence.** On every hosted platform the in-app feed (items, read/seen/archived state, preferences) lives in the vendor's database. The browser talks to the vendor's API directly with a token that Cadence's server signs. Cadence keeps only the events and the user IDs it sends. That conflicts with the map's working assumption that "every Notification exists in-app" as a Cadence row, unless Cadence also keeps its own copy.
- **Free tiers all fit Cadence's volume (about 10,000 a month), but they differ in what they meter and what they leave out:**
  - **Knock:** 10,000 messages. Preferences and digests are included. Each channel counts separately, so in-app plus email is 2. Data is US-only.
  - **Novu Cloud:** 10,000 workflow runs. A run is one subscriber and one workflow, whatever the channels. Limits: 5 workflows, 24 h activity retention, hard stop with HTTP 402 at the cap. EU region available on Free.
  - **Courier:** 10,000 sends. Pay-as-you-go above that at $0.005 per send. The EU datacenter is paid plans only.
  - **SuprSend:** 10,000 notifications. Preferences and digests are not on Free.
- **Only Novu can be self-hosted.** Its core is MIT. But self-hosting means MongoDB, Redis, S3-compatible storage, and API, worker, WebSocket and dashboard services. That is far more infrastructure than Cadence's single `react-router-serve` process and SQLite file (ADR 0006). SuprSend offers BYOC/self-host only on Enterprise. Knock and Courier are SaaS only.
- **Best fit if Cadence buys:** **Novu Cloud.** It meters per run, not per channel. Its EU region is on the free tier. Its code-first Framework keeps workflows and React Email templates in the repo, which lowers lock-in. It also has an open-source exit path. **Knock** is the most polished runner-up: it has the most generous free features and environments with commits and promotion, but it is US-only and meters per channel.
- **Build vs buy:** for v1 as scoped in #2 (a handful of event types, in-app plus Resend email plus Discord webhooks for staff, load-time refresh), building is smaller than it looks. The SSE, email and Discord research already covers each piece with no new services. The platforms earn their cost once preferences UIs, digests, multi-channel fallbacks or more channels (push, Slack, SMS) are on the table. See the table in section 6.

## 1. Repo facts that shape the fit

- **One process, one SQLite file:** Cadence runs as one process on one SQLite file through Drizzle (`docs/adr/0006-one-sqlite-file-through-drizzle.md`). No queue, Redis or Mongo is present.
- **Integer user IDs that get reused:** user IDs are autoincrement integers (`app/db/schema.ts`, `users.id`). `npm run db:seed` recreates them, so user `3` after a reseed is not the same person as user `3` before. A vendor that keys feeds by user ID will show stale items to the new user `3` unless the IDs sent to it are namespaced (for example `dev-<seedRunId>-3`) or the vendor environment is wiped on reseed.
- **DevUI user switcher:** the dev login swaps the session's user ID (`app/routes/api.switch-user.ts`, `setCurrentUserId` in `app/lib/session.ts`). With a vendor inbox, every switch also has to hand the client a new vendor user token or HMAC hash and re-open the vendor's WebSocket. The SSE research (#3) found the same re-auth cost for a home-grown stream.
- **Seeded email addresses:** seeded users have `@ralph.dev` addresses (#4). All four vendors would really deliver to them in a dev environment unless sandboxed. See section 4.

## 2. Platform by platform

### Knock

- **What it takes over:**
  - Workflows with batch/digest, delay, branch and fetch steps.
  - Channels: in-app feed, email, chat, push and SMS.
  - Preferences, Liquid templates and layouts.
  - Free includes "Batching/digests, preferences, ... scheduled workflows, and the Feed API", plus unlimited workflows, environments, feeds per recipient and feed retention. ([pricing](https://knock.app/pricing))
- **Channels:**
  - Email providers include Resend, Postmark, Amazon SES and others, plus a built-in "Knock email" test channel. ([integrations](https://knock.app/integrations?type=channel))
  - Discord works by incoming webhook or by bot plus `channel_id`. Both are stored as the recipient's channel data. The docs describe channel posts only, not DMs. ([Discord](https://docs.knock.app/integrations/chat/discord))
- **In-app feed and where it lives:**
  - The feed is "a per-user list of in-app messages" served by Knock's API. Updates come over WebSocket ("websocket support, no infrastructure setup required"). ([in-app overview](https://docs.knock.app/in-app-ui/overview))
  - The client calls Knock directly with a public key. Real-time traffic goes to `knock.app` subdomains, so Cadence's Content Security Policy must allow them.
  - Production needs **enhanced security mode**: Cadence's server signs a user token with RS256 using Knock's signing key (`sub` = user ID). Without it, "a request with your public key can act as any user". ([security](https://docs.knock.app/in-app-ui/security-and-authentication))
  - Data is hosted on AWS in the USA. ([subprocessors](https://knock.app/legal/subprocessors), [DPA](https://knock.app/legal/data-processing-addendum))
- **SDKs:** `@knocklabs/node` 1.41.1 (Apache-2.0) and `@knocklabs/react` 0.15.1 (MIT, React 17–19), from the npm registry. The JS SDKs are open source at [knocklabs/javascript](https://github.com/knocklabs/javascript).
- **Pricing:**
  - Free: 10,000 messages a month. Over the cap, Knock doesn't block sends ("We don't hard cap your messages") and asks you to add billing.
  - Starter: $250/month for 50,000, then $0.005 per message.
  - A message is "a single message delivered to a single user on a single channel", so in-app plus email to one user is 2. ([pricing](https://knock.app/pricing))
- **Self-hosting:** none.
- **EU residency:** none on Knock's own pages. A competitor (Courier) says Knock expects EU support by end of 2026 ([Courier blog](https://www.courier.com/blog/eu-data-residency-notifications)). This is unverified; ask Knock.
- **Dev and tests:**
  - Environments (Development, Production, custom) each have separate data and version-controlled workflows, with commit, promote and rollback. The Knock CLI and Management API can pull and push resources. ([environments](https://docs.knock.app/concepts/environments))
  - **Sandbox mode** per channel, for every channel except in-app: Knock "generates and previews messages but never calls the downstream provider". That suits seeded `@ralph.dev` users. ([integrations overview](https://docs.knock.app/integrations/overview))
- **Lock-in:** templates are Liquid and live in Knock (or pulled to files with the CLI). The feed history lives in Knock.

### Novu

- **What it takes over:** the same core as Knock: workflows with digest and delay steps; Inbox, email, SMS, push and chat; subscriber preferences.
- **Channels:**
  - Resend is a supported email provider ([Resend](https://docs.novu.co/platform/integrations/email/resend)).
  - Discord is **webhook-only**, with the webhook URL stored on each subscriber: "Novu only supports the Discord Webhook integration". That covers the staff-channel case from #5 but not Student DMs. ([Discord](https://docs.novu.co/platform/integrations/chat/discord))
- **In-app feed and where it lives:**
  - `<Inbox />` from `@novu/react` (3.21.1, ISC, React 18/19) is made of Bell, Notifications, InboxContent and Preferences sub-components. Headless hooks are available for a fully custom UI.
  - Data is "synchronized with the Novu backend in real-time" ([Inbox overview](https://docs.novu.co/platform/inbox/overview)). On Cloud it lives in Novu's US or EU region. Self-hosted, it lives in your own MongoDB.
  - Production auth is HMAC-SHA256 of the `subscriberId` with the secret key, passed as `subscriberHash`. Without it, anyone who knows the public app ID can guess another user's ID and read their feed. EU apps set `apiUrl: https://eu.api.novu.co` and `socketUrl: wss://eu.socket.novu.co`. ([prepare for production](https://docs.novu.co/platform/inbox/prepare-for-production))
- **Server SDKs and workflows as code:**
  - `@novu/api` (3.21.0) is the server SDK.
  - **Novu Framework** (`@novu/framework` 2.14.0) defines workflows in your own code behind a "Bridge Endpoint" that Novu Cloud calls. Workflows "can live in your source control" and content can be hydrated from local data ([Framework](https://docs.novu.co/framework/overview)).
  - Email steps can render React Email from your code ([React Email](https://docs.novu.co/framework/content/react-email)). That matches the #4 choice and keeps templates portable.
  - A quickstart exists for Remix, the closest to React Router 8. A Bridge route in Cadence would be a resource route.
- **Pricing:** ([pricing](https://novu.co/pricing), [billing](https://docs.novu.co/platform/account/billing))

  | Plan | Price | Runs a month | Workflows | Activity retention | Other |
  | --- | --- | --- | --- | --- | --- |
  | Free | $0 | 10,000 | 5 | 24 h | 2 environments, 3 team members, US **and EU** data residency |
  | Pro | from $30/month | 30,000 | 20 | 7 days | overage $1.20 per 1,000 |
  | Team | from $250/month | 250,000 | 100 | 90 days | |

  - "A workflow run is one execution of a workflow for one subscriber." Subscribers, messages, steps and provider costs are not billed.
  - Runs in **all environments** count toward the total.
  - "Free stops new workflow runs at its 10,000 included runs": triggers then return HTTP 402.
  - The pricing table's column alignment was partly ambiguous when fetched, so check these figures in the dashboard.
  - The 5-workflow limit matters if each notification type is its own workflow.
- **Self-hosting:**
  - The core is MIT. The `enterprise/` folder has a commercial licence ([novuhq/novu](https://github.com/novuhq/novu), about 40k stars, `@novu/react-native@v3.21.1` released 2026-12-02).
  - The minimum setup is one 4 vCPU / 8 GB VM running all services, plus MongoDB (2 GB RAM, 20 GB disk), Redis (2 GB, AOF on the queue) and S3-compatible storage. The recommended setup is 3× API, worker and WS VMs, an Atlas M20 and two 8 GB Redis clusters. ([self-hosting](https://docs.novu.co/community/self-hosting-novu/overview))
  - Self-hosted keeps digest, preferences and the Inbox components. It loses snooze, branding removal, email activity tracking, more than 2 environments, SSO/RBAC/MFA and DPAs, and is limited to 1 team member. ([comparison](https://docs.novu.co/community/self-hosted-and-novu-cloud))
- **Dev and tests:** a Development environment is included on Free. Framework workflows run from the local app. Seeded users still need care (namespaced subscriber IDs, a dev email integration pointing at Mailpit or a test provider). No sandbox switch like Knock's was found in the pages read.
- **Lock-in:** the lowest of the four. With Framework, workflows and templates are TypeScript in the repo. With self-hosting as a fallback, the feed data can be moved in-house without changing the client.

### Courier

- **What it takes over:**
  - Journeys/automations and broadcasts, a template designer, preferences, Inbox and toasts.
  - Batching/digests is listed but not tied to a tier on the pricing page.
  - Free (Developer) includes "Journeys and broadcasts, the MCP server, CLI, SDKs". ([pricing](https://www.courier.com/pricing))
- **Discord:** bot token, addressed by user ID (DM) or channel ID. "The user you're trying to message must be a member of a server the bot is installed in", which matches the constraint found in #5. ([Discord](https://www.courier.com/docs/external-integrations/direct-message/discord))
- **In-app feed and where it lives:**
  - `@trycourier/courier-react` v9 (9.3.6, MIT, React 18+) or the framework-free `@trycourier/courier-ui-inbox`.
  - Cadence's backend signs a JWT with the Courier API key, and the client calls `signIn({ userId, jwt })`. Inbox "sync[s] in real time across a user's devices". ([Inbox](https://www.courier.com/docs/platform/inbox/inbox-overview))
  - Data lives in Courier's US datacenter. The separate **EU datacenter** (Ireland, with its own Inbox host and `wss://realtime.eu.courier.io`) is "available on every paid plan: Business and Enterprise". ([EU datacenter](https://www.courier.com/docs/platform/workspaces/eu-datacenter.md))
- **Server SDK:** `@trycourier/courier` 10.3.0 (Apache-2.0).
- **Pricing:**
  - Developer: free for 10,000 sends a month.
  - Business: $0.005 per send for **every** send, including the first 10,000 (so 50,000 costs $250).
  - Courier's own guides say one Send-API call to one recipient counts once across channels, but each Send node in a Journey counts separately ([Courier vs Knock guide](https://www.courier.com/guides/courier-vs-knock-notification-system); this is vendor marketing).
- **Self-hosting:** none.
- **Lock-in:** templates are in Courier's designer format.

### SuprSend

- **What it takes over:** multi-step workflows with branching and conditions, Inbox, preferences and digests. Resend is a supported email vendor ([Resend](https://docs.suprsend.com/docs/resend)).
- **In-app feed:** `@suprsend/react` 1.6.0 (MIT), which replaced `@suprsend/react-inbox`. Auth moved from HMAC to "signed JWT user tokens". ([Inbox React](https://docs.suprsend.com/docs/inbox-react)) Data is stored by SuprSend; the docs read don't name a region.
- **Server SDK:** `@suprsend/node-sdk` 1.15.1.
- **Pricing:** ([pricing](https://www.suprsend.com/pricing))
  - Free: 10,000 notifications a month, Inbox **with SuprSend branding**, workflows, multiple environments and 30-day logs.
  - **Not on Free:** preferences (channel preferences, categories, preference centre) and digests/batching.
  - Essentials: $100/month for 50,000, then $2 per 1,000.
  - A custom data-centre region and self-hosted/BYOC are Enterprise only.
- **Fit:** the free tier lacks two things v1 likely needs (preferences, digests). The cheapest tier with both is $100/month.

### Alternatives considered

- **MagicBell:** Builder is free for 1,000 deliveries a month. Deliveries are counted per channel per user. The next tier, Startup, is $249/month for 50,000. ([pricing](https://www.magicbell.com/pricing)) The free tier is too small to be a real option.
- **Build in Cadence:** see section 6.

## 3. What Cadence still builds with any platform

- **Emitting events.** Call `trigger(workflowKey, recipients, payload)` wherever a domain event happens (Refund Request approved, Enrollment created, and so on). This is the "how notifications get created in code" question from #2. A platform makes it an outbound HTTP call inside or after the request, so Cadence still needs an approach to retries or an outbox.
- **Syncing identity.** Push users (ID, name, email, role) to the vendor and keep them in sync. Store Discord webhook URLs or bot channel IDs as vendor channel data.
- **A token endpoint.** Sign per-user vendor tokens (Knock RS256 JWT, Novu HMAC, Courier JWT, SuprSend JWT), hand them to the client, and refresh them when the DevUI user switches.
- **Template content and the event-to-recipient mapping** (which roles get which types). The platform runs the workflow but doesn't know Cadence's domain.
- **Handling events that change later** (a deleted comment, a failed Refund). All four can mark or delete messages through their APIs, but Cadence must call them.
- **Retention and erasure.** GDPR deletion means calling the vendor's delete-user API as well as deleting the Cadence row.
- **Domain setup.** Resend domain authentication (SPF, DKIM, DMARC) from #4 is still needed. The platform calls Resend with Cadence's key.

## 4. Dev and tests (DevUI switcher, seeded users)

- **Use a vendor dev environment, never production.** Knock and Novu include one on Free. Courier and SuprSend support test environments; Courier counts test sends toward the bill ([pricing FAQ](https://www.courier.com/pricing)), and so does Novu ([billing](https://docs.novu.co/platform/account/billing)).
- **Stop real delivery to `@ralph.dev`.** Knock's per-channel sandbox mode does this out of the box. For the others, configure the dev environment's email integration to point at a test destination (Resend `delivered@resend.dev`, or Mailpit if the vendor can reach it, which a cloud vendor can't for a local Mailpit).
- **Namespace user IDs per seed run** so reseeding doesn't leak old feed items into new users (section 1).
- **Mock the platform in tests.** Unit and integration tests (`npm run test`) should not call the vendor. Wrap the SDK in a `notify()` seam and use an in-memory fake, the same pattern #4 recommended for email.
- **The in-app inbox needs network access in dev.** Offline dev loses the bell entirely, unlike a home-grown feed read from SQLite.

## 5. Lock-in and exit cost

| | Feed data export | Templates | Workflows | Exit path |
| --- | --- | --- | --- | --- |
| Knock | Through API (messages per user) | Liquid in Knock (CLI can pull to files) | Dashboard or CLI/mAPI | Rewrite client UI, triggers and templates |
| Novu | API; self-hosted means your own MongoDB | React Email in repo (Framework) | TypeScript in repo (Framework) | Self-host Novu, or rewrite UI only |
| Courier | API | Courier designer | Dashboard Journeys | Rewrite client UI, triggers and templates |
| SuprSend | API | SuprSend templates | Dashboard | Rewrite client UI, triggers and templates |

Every exit means replacing the vendor's React inbox, the token endpoint and the trigger calls. Past feed state (read/seen) has to be exported through the API, or it is lost. (Export endpoints were not checked in detail; this is an inference from each vendor having per-user message APIs.)

## 6. Build vs buy for Cadence v1

| Concern | Build (#3, #4, #5) | Buy (Novu / Knock) |
| --- | --- | --- |
| In-app feed storage | `notifications` table in SQLite, next to the domain data; joins and deletes are trivial | Vendor DB (US for Knock, US/EU for Novu); Cadence keeps no copy unless it duplicates |
| Real-time | Load-time refresh plus polling now, SSE later on one machine (#3) | Vendor WebSocket, no work, but CSP and token refresh |
| Email | Resend + React Email + Mailpit/in-memory transports (#4) | Vendor calls Resend; React Email via Novu Framework, Liquid on Knock |
| Discord | Webhook `fetch` for staff, bot later (#5) | Novu webhook only; Knock webhook or bot; Courier bot (DMs) |
| Preferences | Build a per-type, per-channel table and settings page | Included (Novu Free, Knock Free; not SuprSend Free) |
| Digests/grouping | Build (a scheduled job, which Cadence has no runner for yet) | Included, the biggest saving |
| Delivery retries and logs | Build a minimal outbox | Included (Novu Free keeps 24 h of logs, Knock 30 days) |
| New infrastructure | None | A vendor account, keys and a token endpoint; self-hosting Novu adds Mongo, Redis and S3 |
| Dev with the DevUI switcher | Works offline; reseeding is harmless | Needs network; namespaced IDs; per-switch token |
| Cost at about 10k a month | $0 beyond Resend | $0 on Free; Knock bills per channel, Novu per run |
| Exit cost | n/a | Medium (Novu with Framework) to high (others) |

**Reading the table:** with v1 limited to event-driven notifications for four roles, in-app first, email and Discord webhooks on top, and no written messages, building needs nothing new. The SQLite feed also keeps Cadence's "every Notification exists in-app" model intact. A platform pays off mainly on **preferences, digests and delivery logs**. Digests are the one piece Cadence has no runner for today. If #11 leans towards buying, Novu Cloud (EU region, per-run metering, workflows and React Email in the repo, open-source fallback) fits best. Knock fits if per-channel metering and US-only hosting are acceptable.

## Sources not fetched or not confirmed

- **Knock EU residency:** no first-party statement found. The "end of 2026" claim comes from a competitor's blog.
- **`knock.app/security`:** returned 404.
- **Courier's free tier:** the pricing page does not state whether Inbox, preferences or log retention are included. Courier's own blog and guide pages say Inbox is included and metered like other sends.
- **Transports:** the docs read do not name the real-time transport for Courier and SuprSend. Courier's EU page lists a `wss://` real-time host.
- **Novu pricing table:** parsed with ambiguous column alignment (section 2).
- **Export APIs and SuprSend data region:** not checked in detail.
