# How could Cadence send notifications to Discord?

Research for issue #5. Researched 2026-12-02 against Discord's developer docs (`docs.discord.com`, the redirect target of the old `discord.com/developers/docs` URLs).

## Short answer

Discord gives a web app three delivery paths:

1. **Channel webhooks.** Post into a server channel. No bot is needed, and the app needs only a URL with a token in it.
2. **A bot account.** Post into server channels, or DM an individual user.
3. **OAuth2 account linking.** This is not a delivery channel by itself. It tells Cadence _who_ the person is on Discord (`identify`), and it can be used to add them to a Cadence server (`guilds.join`). That shared server is what makes bot DMs possible.

A per-user DM is feasible, but only with conditions:

- Cadence needs a bot.
- The user must share a server with that bot.
- The user must have opted in explicitly.

Webhooks cannot reach a person's DMs at all. Discord's docs offer no supported way for an app to start a DM with someone who shares no server with it.

## Option 1: Channel webhooks (server-channel posts only)

**How it works**

- An incoming webhook (type `1`) "post[s] messages to channels with a generated token". The app sends `POST /webhooks/{webhook.id}/{webhook.token}`, and that call needs no bot user or other auth. [Webhook resource](https://docs.discord.com/developers/resources/webhook)
- Message limits: `content` can be "up to 2000 characters" and `embeds` "up to 10". Every message needs at least one of content, embeds, components, file or poll. [Webhook resource](https://docs.discord.com/developers/resources/webhook)
- The webhook docs only describe guild (server) channels, plus threads in forum and media channels via `thread_id`/`thread_name`. They never describe a webhook in a DM. [Webhook resource](https://docs.discord.com/developers/resources/webhook)

**Ways to get a webhook**

- **Manual paste.** Someone with the `MANAGE_WEBHOOKS` permission creates the webhook in Discord, using channel settings or `POST /channels/{id}/webhooks` ("Requires the `MANAGE_WEBHOOKS` permission"). They then paste the URL into Cadence. [Webhook resource](https://docs.discord.com/developers/resources/webhook)
- **OAuth2 `webhook.incoming` scope.** Cadence sends the user through the authorization-code flow and "the user then picks the channel". The token response then includes a `webhook` object with `id`, `token`, `url`, `channel_id` and `guild_id`. Discord creates a new webhook for each authorization, so Cadence has to store every id/token pair. [OAuth2 topic](https://docs.discord.com/developers/topics/oauth2)

**Opt-in:** a server manager chooses a channel. Individual members do nothing, and every member who can see the channel sees every message.

**Rate limits:** limits are per top-level resource, so each webhook has its own bucket. Discord says not to hard-code limits but to read the `X-RateLimit-*` headers and honour `Retry-After` on a 429. If a webhook returns 404, the app "should not attempt to use it again", because repeated attempts get the app temporarily restricted. Cadence should therefore delete a stored webhook as soon as it 404s. [Rate limits](https://docs.discord.com/developers/topics/rate-limits)

**Effort:** lowest. Sending is a single `fetch` to a stored URL. The app needs no gateway connection and no bot token.

## Option 2: Bot account (server channels and DMs)

**How it works**

- An admin installs the bot into a server with the `bot` scope ("puts the bot in the user's selected guild"). Server installs "must be authorized by a server member with the `MANAGE_GUILD` permission". [OAuth2 topic](https://docs.discord.com/developers/topics/oauth2), [Application resource](https://docs.discord.com/developers/resources/application)
- **DMs:** `POST /users/@me/channels` "Create[s] a new DM channel with a user". If a DM channel already exists, Discord returns it. The bot then sends its messages to that channel. [User resource](https://docs.discord.com/developers/resources/user)
- **Mutual server required:** error `50278` is "Cannot send messages to this user due to having no mutual guilds". Error `50007` is "Cannot send messages to this user", which covers cases such as a user who has blocked the bot or turned off DMs from server members. [Opcodes and status codes](https://docs.discord.com/developers/topics/opcodes-and-status-codes)
- **User-installed apps (`integration_type=1`) do not solve the no-shared-server case.**
  - They are visible "only to the authorizing user", and the install parameter only applies with `applications.commands`. [Application resource](https://docs.discord.com/developers/resources/application), [OAuth2 topic](https://docs.discord.com/developers/topics/oauth2)
  - Discord's docs describe no way for such an app to start a DM; it can only reply to the user's own interactions.
  - A proposal for a "one-time DM token" sent after an interaction is still only a proposal. [discord-api-docs discussion #8106](https://github.com/discord/discord-api-docs/discussions/8106) (unofficial; this is a proposal, not shipped behaviour)

**Getting the user into a shared server (optional)**

- If Cadence runs its own Discord server, it can use the OAuth2 `guilds.join` scope with `PUT /guilds/{guild.id}/members/{user.id}`. This call needs the user's access token and a bot token from the same application. The bot must already be in that server and hold `CREATE_INSTANT_INVITE`. Discord returns 201 when it adds the user and 204 if they were already a member. [Guild resource](https://docs.discord.com/developers/resources/guild)

**Rate limits and anti-spam**

- There is a global cap of "up to 50 requests per second" per bot, on top of per-route buckets. [Rate limits](https://docs.discord.com/developers/topics/rate-limits)
- 401, 403 and 429 responses count as invalid requests. At "10,000 per 10 minutes", Cloudflare temporarily bans the IP. Repeated 403s from users who cannot be messaged (`50007`/`50278`) count towards this, so Cadence must stop retrying those users. [Rate limits](https://docs.discord.com/developers/topics/rate-limits)
- On Create DM: "You should not use this endpoint to DM everyone in a server about something." DMs "should generally be initiated by a user action", and "if you open a significant amount of DMs too quickly, your bot may be rate limited or blocked from opening new ones". The matching error is `40003` "You are opening direct messages too fast". [User resource](https://docs.discord.com/developers/resources/user), [Status codes](https://docs.discord.com/developers/topics/opcodes-and-status-codes)

**Opt-in:** the user links their Discord account (Option 3), turns on Discord notifications in Cadence, and shares a server with the bot. They must also not have blocked the bot or turned off DMs from server members.

**Effort:** medium. Cadence has to register an app and keep a bot token as a secret. For sending only, REST calls are enough and Cadence needs no gateway connection. It needs a queue or backoff that honours rate-limit headers, plus handling for `50007`/`50278`/`40003`.

## Option 3: OAuth2 account linking (identity, prerequisite for DMs)

- `identify` "allows `/users/@me` without `email`", which is enough to record the user's Discord ID against their Cadence user. `email` adds the user's email address. [OAuth2 topic](https://docs.discord.com/developers/topics/oauth2)
- `guilds.join` lets Cadence add the user to its own server (see Option 2).
- `dm_channels.read` is "only available to approved partners". Cadence does not need it to _send_ DMs through a bot, and it should not depend on any scope that needs approval. [OAuth2 topic](https://docs.discord.com/developers/topics/oauth2)
- Linking puts no message anywhere. Its job is to tie a Discord ID to a Cadence user and to record consent.

## Discord developer terms and policy

The Developer Policy page (`support-dev.discord.com`, the redirect target of `docs.discord.com/developers/policies-and-agreements/developer-policy`) returned HTTP 403 to automated fetches. The wording below comes from a search-engine excerpt of that page, not from a direct read, so check it before relying on it:

- "Do not contact users on Discord without their explicit permission. This includes frequently sending unsolicited direct messages and/or sending direct messages not directly related to maintaining or improving an Application's functionality." [Discord Developer Policy](https://support-dev.discord.com/hc/en-us/articles/8563934450327-Discord-Developer-Policy)
- The policy also forbids marketing messages and automated messages "for the purpose of maintaining activity in a Discord server". [Discord Developer Policy](https://support-dev.discord.com/hc/en-us/articles/8563934450327-Discord-Developer-Policy)
- The Community Guidelines ban "unsolicited bulk messages (or spam)". [Community Guidelines](https://discord.com/guidelines)

What this means for Cadence:

- DMs need an explicit, recorded opt-in for each user.
- DMs must be about the user's own activity, such as an enrollment, a refund decision or a new lesson in a course they are taking.
- Cadence must never send promotional broadcasts, such as "new course on sale", by DM. Those belong in a channel webhook that a server admin chose to set up.

Discord's Developer Terms of Service (`support-dev.discord.com/hc/en-us/articles/8562894815383`) was also blocked (403). Before any build, someone should read it by hand for its rules on storing API data, privacy policy requirements and deletion requests.

## Fit by Cadence role

| Role               | Realistic option                                                                                                   | Why                                                                                                                                        |
| ------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ |
| **Instructor**     | Channel webhook for each course or community server (manual paste or `webhook.incoming`)                           | Instructors often run a Discord server for their course and can manage its webhooks. Course-wide news is a broadcast, so it belongs in a channel, not in DMs. |
| **Platform Admin** | Channel webhook into an internal ops/staff channel                                                                 | Operational alerts such as refund requests and failed jobs go to a small staff channel. This is the simplest option and needs no bot.      |
| **Team Admin**     | Channel webhook into the team's own server (`webhook.incoming`), or a bot DM if they have opted in                 | Team-licence events concern one admin. A webhook lets a company route these alerts to its own server without Cadence running a bot there.  |
| **Student**        | Bot DM after OAuth2 linking and opt-in, with a mutual server (for example Cadence's own server joined via `guilds.join`) | This is the only per-person path. It needs the most from the student (link, opt in, stay in a shared server), and it is the most constrained by Discord's anti-spam rules. |

## Recommendation for the map

- **Start with channel webhooks.** They need no bot, have the fewest policy risks, and fit the Instructor, Platform Admin and Team Admin roles. `webhook.incoming` gives a cleaner "Connect Discord channel" button than pasting URLs.
- **Treat student DMs as a separate, later decision.** It needs several pieces:
  - a Cadence Discord server, or a requirement that students share a server with the bot
  - OAuth2 linking with `identify` and possibly `guilds.join`
  - a stored consent record
  - DM-rate handling, plus dropping undeliverable users on `50007`/`50278`
- **Do not plan on DMs to a user with no shared server.** Discord's docs offer no supported mechanism for it.

## Open questions

- The exact current wording of the Developer Policy and Developer Terms of Service. Both pages blocked automated fetches, so someone has to read them in a browser.
- Whether Cadence would run its own Discord server. Student DMs depend on that choice.
- The numeric per-webhook rate limit. Discord deliberately leaves it undocumented ("don't hard-code limits"), so Cadence has to read the response headers at runtime.
