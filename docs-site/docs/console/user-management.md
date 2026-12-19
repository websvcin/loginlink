---
title: Managing Users
---

# Managing Users

**Console → Users** lists everyone in your organization. Search and paging apply once you have more than a page of results, so the list stays fast at any size.

## Finding someone

- **Search** matches name and identifier (email, mobile, username, etc.).
- Filter by **status** and, if you use them, **tags**.
- Results are paged 24 at a time; the same search and filters carry across pages and across any action you take from the list.

The same search-and-page pattern is used on **Apps**, **Roles**, and **Tenant Admins** — each lists 24 at a time with a search box.

![The Console Users list, showing total/active/suspended counts and a single user row with its relationship tag and Actions menu](/img/screenshots/console-users-list.png)

## The User Detail page

Selecting a user opens one page with several tabs, all scoped to that user:

| Tab | What's there |
|---|---|
| **Overview** | Profile fields, identifiers, and edit access. |
| **Roles & Access** | Tenant-wide and per-app role grants for this user. |
| **Sessions & Devices** | Active sessions, trusted devices, and the ability to revoke either. |
| **Risk & Security** | The latest risk score with what contributed to it, score history, enrolled MFA methods, recovery codes, active sessions and lock state. |
| **Connected Apps** | Which of your OAuth apps this user has authorized, and the ability to revoke access. |
| **Access rules** | Rules for this person only (travel allowance, IP allow-list, allowed hours, methods, device limit), plus the rules that reach them through their tag or the organization. See [Access Rules](./access-rules). |
| **Activity** | A timeline of what happened on this account — see below. |

Every tab shares the same header (name, status, quick actions), so switching tabs never loses context on who you're looking at.

![The User Detail page's Overview tab, showing the shared header, the tab strip, sign-in activity, and profile fields](/img/screenshots/console-user-detail.png)

## Resetting a password

From the Overview tab, **Send password reset link** generates a reset link (valid 60 minutes) and emails it to the user through your tenant's configured notification channels. The link itself is also shown directly on the page — not via a redirect, so it's never carried through a cookie — with a one-click **Copy** button, in case you need to hand it to the user yourself (over the phone, in person, etc.) or the email didn't go through. If delivery failed, the page says so plainly (**"not emailed, share it yourself"**) instead of claiming success; either way, the action is recorded on the user's Activity tab.

## Risk circle, locking and unlocking

In the Users and Admins lists, each person has a coloured circle with their latest sign-in risk score (green low, amber medium, red high, grey dash when nothing has been scored yet, a padlock when locked). Clicking it opens the Risk & Security tab. Admin sign-ins are scored the same way as everyone else's.

There are two different ways an account stops being able to sign in:

- **Suspend** is the longer-term switch. It stays until you **Restore** the account.
- **Lock** is a timed block on new sign-ins. An account is locked **automatically** for a while after repeated wrong passwords, and an admin can also lock it **on purpose** from the **Lock** button in the user header: 15 minutes to 7 days, a custom length, or **until I unlock it**, with an optional reason, an option to end the person's current sessions too, and a stronger option to **also end access now** (see below). A locked account shows a red banner on every tab with who locked it and why, and **Unlock now** clears it (manual or automatic).

You cannot lock your own account. Every lock and unlock is written to the audit log.

### End access now

Locking or ending a session only stops **new** sign-ins and kills the browser session — passes already issued (refresh tokens, access tokens) keep working until they expire in any app that doesn't check back with LoginLink on every call. **End access now**, from the user header's row menu, goes further: every session, refresh token, and already-issued access/ID token this person currently holds stops working **immediately**. The account itself is untouched — not locked, not suspended — so they can sign in again right away; this only ends what they're currently holding.

The same "also end access now" checkbox is offered next to **Also end their current sessions** on the Lock popover, and next to **Also revoke access to this app** when removing a tenant-wide or app-specific role on the **Roles & Access** tab — each is its own, independent checkbox. Available via the Management API too: `POST /api/v1/users/{id}/end-access` and `DELETE /api/v1/users/{id}/roles/{roleId}?endAccess=true` — see [Management API](../api-reference/management-api-reference#end-access-now--managesessions).

## The Activity tab

The Activity tab has two views, switched with a toggle at the top:

- **Account Activity** — everything that happened *to* this account: sign-ins, profile changes, MFA changes, role grants, session revocations, and so on — regardless of whether the user did it themselves or an admin did it for them.
- **Admin Actions** — administrative actions taken *on* this account by a tenant admin, when the account itself is a tenant admin. See below for exactly what this includes.

Each entry shows what happened, when, and — where it's recorded — who did it and from where. Above the timeline, the Activity tab gives an investigation summary:

- **Snapshot**: last sign-in, when the password last changed, MFA method and recovery codes left, failed sign-ins in the last 30 days.
- **Where this account has been used**: one row per location with the IP addresses, devices, sign-in count and first and last seen, so you can see at a glance whether someone signs in from one place or several. Locations come from the IP address and are approximate.
- **Devices used** and **Failed sign-ins by source** (IP, approximate location, attempts).
- **Download CSV**: the events with IP, location and device, for a case file.

Admin Actions only appears for accounts that are themselves tenant admins, and only covers a specific set of actions with confirmed attribution — see [Investigating an Admin's Actions](./admin-actions-and-audit) for exactly what's included and why. For a full, unfiltered record of everything your organization has done, see [Audit Logs](../security-compliance/audit-logs).
