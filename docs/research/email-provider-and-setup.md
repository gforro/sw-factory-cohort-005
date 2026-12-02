# Email provider and setup for Cadence notifications

Research for issue #4 ("Which email provider and setup fit Cadence?"), part of map #2 (Notifications v1).
Sources were checked on 2026-12-02. Prices and limits change, so check them again before you commit to a provider.

## TL;DR

- **Provider:** Resend is the best fit for a small React Router 8 + Node app. It has a 3,000/month free tier, a first-party `resend` Node SDK, native React Email support, custom headers, and idempotency keys. Postmark is the strongest alternative: it keeps transactional and broadcast mail on separate streams. Amazon SES is the cheapest at volume, but it takes the most setup (sandbox, IAM).
- **Dev:** Put sending behind a small `sendEmail` seam with swappable transports. Never call a real provider in dev or tests. Seeded users have addresses on `ralph.dev`, which looks like a real domain, so a misconfigured dev box could deliver real mail. Use Mailpit (local SMTP plus a web inbox) for manual checks and an in-memory or Nodemailer `jsonTransport` capture for tests.
- **Templating:** React Email. It uses the React and TypeScript the app already has, renders to HTML and plain text, and plugs into every candidate provider.
- **Legal/deliverability:** Notification emails about a user's own account activity are most likely *transactional or relationship* messages. They are largely exempt from CAN-SPAM, and Gmail does not require one-click unsubscribe for them. Even so, authenticate the sending domain with SPF, DKIM, and DMARC, and give every notification email an unsubscribe or preferences link plus RFC 8058 one-click headers. It's cheap, it protects sender reputation, and it covers any notification type that drifts toward promotional.

## 1. Candidate providers

| Provider | Free tier | Cheapest paid | Node SDK | Notes |
| --- | --- | --- | --- | --- |
| **Resend** | 3,000 emails/mo, 100/day, 3 domains | Pro $20/mo for 50,000; overage $0.90 per 1,000 | `resend` | `react` param takes React Email components (Node SDK only); `headers`, `text`, `tags`; `Idempotency-Key` header (24h) |
| **Postmark** | Developer: 100 emails/mo, no overage | Basic $15/mo for 10,000; overage $1.80 per 1,000 | `postmark` (`ServerClient`) | Separate transactional and broadcast "Message Streams"; `Headers` array for custom headers; `POSTMARK_API_TEST` token accepts sends without delivering |
| **Amazon SES** | No permanent free tier; new accounts get up to $200 in AWS Free Tier credits | $0.10 per 1,000 (à la carte) | AWS SDK v3 (SES API v2) | New accounts start in a sandbox: verified recipients only, 200 msgs/24h, 1 msg/s, until production access is granted (initial response within 96h) |

Sources:
- Resend pricing: https://resend.com/pricing
- Resend Node.js guide: https://resend.com/docs/send-with-nodejs
- Resend send-email API reference: https://resend.com/docs/api-reference/emails/send-email
- Postmark pricing: https://postmarkapp.com/pricing
- Postmark send API: https://postmarkapp.com/developer/user-guide/send-email-with-api
- SES pricing: https://aws.amazon.com/ses/pricing/
- SES send API: https://docs.aws.amazon.com/ses/latest/dg/send-email-api.html
- SES sandbox: https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html

Fit for Cadence: notification volume on a course platform is low, probably well under 3,000/month early on. That puts Resend free, then Resend Pro, as the cheapest no-ops path. Postmark's free tier (100/month) is only enough for testing, and nothing sits between 100 and 10,000. SES needs AWS credentials and a production-access review, which is heavy for a single `react-router-serve` process. All three support custom headers, which List-Unsubscribe needs.

Resend's test addresses (`delivered@`, `bounced@`, `complained@`, `suppressed@resend.dev`) simulate delivery events in staging without hurting domain reputation (Resend Node.js guide).

## 2. Catching email in dev and tests

Seeded users (`scripts/seed.ts`) have addresses such as `alex.rivera@ralph.dev`. They aren't real inboxes, but they sit on a real-looking domain. Dev therefore has to *capture* email and never send it. Options:

- **Mailpit** is a local SMTP server with a web UI that "acts as an SMTP server, provides a modern web interface to view & test intercepted emails". Install it with `brew install mailpit` or Docker. The defaults are SMTP on `1025` and the web UI on `8025`. It also has a REST API for integration tests. Sources: https://mailpit.axllent.org/docs/, https://mailpit.axllent.org/docs/install/
- **Nodemailer non-delivery transports.** `jsonTransport: true` returns the message as JSON, and `streamTransport: true` returns the raw RFC 822 message. Neither sends anything, so both suit unit and integration tests. Source: https://nodemailer.com/transports/stream
- **Provider test modes** (Postmark `POSTMARK_API_TEST`, Resend `*@resend.dev`) are for staging, not local dev, because they still need network access and an API key.

Suggested shape (an inference, not from a source): one `sendEmail(message)` module that picks a transport from env. Use `resend` in production, SMTP to Mailpit in dev, and an in-memory array in Vitest. The app has no env-config convention yet, so this would be the first. The map's open question "How email and Discord messages show up in dev" could also be answered by an in-app "dev outbox" page in the DevUI that lists captured messages. That needs no extra process. Mailpit gives a more faithful rendering.

## 3. Templating

- **React Email** is a set of components (Html, Container, Button, Text, …) that replace hand-written table markup. `render` (imported from `react-email` in the current docs) is async and returns HTML. `toPlainText(html)` gives the text part, and `pretty` formats the HTML. It integrates with Resend, Nodemailer, Postmark, AWS SES, Mailgun, SendGrid and others. Sources: https://react.email/docs/introduction, https://react.email/docs/utilities/render
- With Resend you can skip `render` and pass the component as `react: Template(props)` (Resend Node.js guide).
- Alternatives: provider-side templates (SES templated send, Postmark templates) or plain template strings. These keep templates out of the repo and out of type-checking, so they fit worse than React Email in a TypeScript React codebase.

Always send a `text` part as well as HTML. Resend auto-generates one from the HTML if you omit `text` (Resend API reference).

## 4. Legal requirements

### CAN-SPAM (US)

- Transactional or relationship messages are "exempt from most provisions of the CAN-SPAM Act". They only must not contain false or misleading routing information. The categories include confirming a transaction, and "changes to the terms or features of a membership, subscription, account…" or the recipient's standing. The FTC warns "the law views these categories narrowly". The *primary purpose* decides: if the subject line or the opening suggests an ad, the message is commercial.
- Commercial messages need accurate headers, a non-deceptive subject, identification as an ad, "your valid physical postal address", and a clear opt-out. Opt-outs must be honoured within 10 business days, and the mechanism must work for at least 30 days after sending. Penalties are up to $53,088 per email.
- Source: https://www.ftc.gov/business-guidance/resources/can-spam-act-compliance-guide-business

Implication for Cadence: events like a Refund Request being approved, a new Enrollment, or a reply to the user's comment are about the user's own account activity and fall in the transactional/relationship bucket. A "new course you might like" message would be commercial. Keep promotional content out of notification emails.

### GDPR / ePrivacy (EU, UK)

- GDPR Art. 6 needs a lawful basis. The *contract* basis covers processing "necessary for the performance of a contract". It "does not apply … for marketing purposes", which need consent or possibly legitimate interests. Source: EDPB SME guide, https://www.edpb.europa.eu/sme-data-protection-guide/process-personal-data-lawfully_en
- Email direct marketing needs prior consent. The narrow "soft opt-in" exception covers existing customers, the sender's own similar products, and a simple free refusal offered both at collection and "at the time of each subsequent communication". Source: UK PECR reg. 22, https://www.legislation.gov.uk/uksi/2003/2426/regulation/22. This implements ePrivacy Directive 2002/58/EC Art. 13; the EUR-Lex text could not be fetched for this note.
- Implication: service notifications about a user's enrolments, refunds, and so on can rely on contract or legitimate interests. The per-type email opt-out the map already anticipates fits the legitimate-interests balancing test and keeps users in control. Storing email preferences per user is enough; no separate consent record is needed unless marketing email is added.

## 5. Deliverability requirements

### Authentication (Gmail and Yahoo)

- **All senders to Gmail** (since 1 Feb 2024) need SPF *or* DKIM, valid forward and reverse DNS (PTR), TLS, RFC 5322-conformant messages, and spam rate below 0.3% in Postmaster Tools (Google recommends below 0.1%). DKIM keys must be at least 1024 bits; 2048 is recommended. Source: https://support.google.com/a/answer/81126
- **Senders of more than 5,000 messages/day to Gmail** need SPF *and* DKIM, DMARC (at least `p=none`), From-domain alignment with SPF or DKIM, and one-click unsubscribe for marketing and subscribed messages (same source).
- **Yahoo:** all senders need SPF or DKIM. Bulk senders need SPF and DKIM, DMARC at least `p=none` with alignment, one-click unsubscribe for "marketing and subscribed messages", unsubscribes honoured within 2 days, and spam rate below 0.3%. Source: https://senders.yahooinc.com/best-practices/
- Gmail FAQ: "One-click unsubscribe is required only for marketing and promotional messages". It gives password resets, reservation confirmations, and form-submission confirmations as transactional examples, and recommends honouring unsubscribes within 48 hours. Google expects to eventually require both SPF and DKIM alignment. Source: https://support.google.com/a/answer/14229414

Cadence will be far below 5,000/day, but the bulk-sender bar is cheap to meet with any of the three providers. Each one has you add DKIM and SPF records for the sending domain. Add a DMARC record yourself, and use a subdomain such as `notify.<domain>` to keep notification reputation apart from people's mail.

### One-click unsubscribe (RFC 8058)

Source: https://www.rfc-editor.org/rfc/rfc8058.html

- Send `List-Unsubscribe` containing exactly one HTTPS URI (a mailto may also be listed), plus `List-Unsubscribe-Post: List-Unsubscribe=One-Click`.
- Both headers must be covered by a valid DKIM signature (listed in `h=`). Otherwise receivers "SHOULD NOT offer a one-click unsubscribe". Provider DKIM signing has to include these custom headers, so check this with the chosen provider; it's not covered in the docs fetched here.
- The receiver POSTs the body `List-Unsubscribe=One-Click` with no cookies or auth. The URI therefore needs to identify the recipient and list itself, and "SHOULD include an opaque identifier or another hard-to-forge component" (for example a signed token). The endpoint "MUST NOT return an HTTPS redirect".
- For Cadence this means a resource route (for example `POST /email/unsubscribe/:token`) whose action verifies a signed token naming the user and notification type, then turns that email preference off. It doesn't depend on the DevUI session. A GET on the same URL can show a confirmation or preferences page for the body link.

Even though transactional mail is exempt, adding these headers and a body link to every notification email is recommended: users who can't easily turn off unwanted notifications mark them as spam, and that counts against the 0.3% threshold.

## Open questions for the map

- Which notification types go to email (decides how many preference toggles there are).
- Sending domain and who owns its DNS.
- Whether to send in-request or from a queue. A single `react-router-serve` process with SQLite suggests an outbox table drained by a timer or worker, with the provider's idempotency key preventing duplicates on retry. This is an inference and needs its own ticket.
- Bounce and complaint webhooks: all three providers offer them, and suppressing bounced addresses protects reputation. Not researched here.
