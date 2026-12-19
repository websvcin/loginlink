---
title: Magic Link
---

# Magic Link

Magic Link is passwordless sign-in by email: a user enters their email address, LoginLink emails them a one-time sign-in link, and clicking it signs them in. It can be enabled as a **primary sign-in method** on the identifier-first `/login` and `/console/login` screens, or as an **MFA step-up factor** (see [Password & MFA](./password-mfa)) — these are configured independently.

## Cross-device sign-in

Magic Link always sends the same kind of link — there's no tenant setting that picks between "direct" and "cross-device" behavior. What happens is decided automatically, each time, by **where the link is opened**:

- Opened in the **same browser** that requested it (the usual case — someone emails themselves a link and clicks it from the same device/browser they're signing in on) — it completes sign-in immediately, with no extra click. LoginLink recognizes this by the waiting browser's own short-lived cookie, set only on the device that asked for the link.
- Opened **anywhere else** — a different device, a different browser, or even the same device but a browser that didn't request the link (e.g. a desktop mid-sign-in, with the email opened on a phone) — it shows an explicit approval screen instead, naming the requesting device and approximate location. The original device shows a live waiting screen with a countdown the whole time; approving on the second device completes sign-in there automatically, with no further action needed on the original device. This is the same "approve on one device, complete on the original device" pattern used for Magic-Link-as-MFA step-up, applied to primary sign-in.

Nothing needs to be turned on for this — it's always live. The only thing tenants can configure is whether that approval screen shows the requesting device and approximate location (**Console → Settings → Magic Link → Cross-device sign-in → Show device & approximate location**, on by default — the real safety net against approving someone else's sign-in out of habit).

### Configurable timing

- **Link expiry** — how long an emailed link stays valid.
- **Poll interval** — how often the waiting device checks for approval.
- **Wait timeout** — how long the waiting device waits before giving up and offering to resend.
- **Resend cooldown** — the minimum time between resend requests, to prevent email flooding.

All four are tenant-configurable in **Console → Settings → Magic Link**.

## Enabling Magic Link

**Console → Connectors → Magic Link** — turn it on as a primary method, an MFA factor, or both. Email delivery uses your tenant's configured SMTP connector; a sending domain and reasonable rate limits are recommended before enabling it broadly.
