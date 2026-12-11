---
title: Roles & Relationships
---

# Roles & Relationships

Beyond the app-specific roles covered in [Apps & Connectors](./apps-and-connectors), your organization has tenant-wide roles, a way for people to ask for a role themselves, a way to sync role assignments from an external system, and a labeling system — Relationship Tags — for governing what different kinds of accounts are allowed to do to themselves.

## Tenant-wide roles

**Console → Roles** defines role names usable across every app in your organization (as opposed to an app-specific role, private to one app). Search and paging work the same as Users and Apps — 24 per page.

Each role's row shows how many users currently hold it. Deleting a role also removes it from every user who had it — there's no orphaned-assignment cleanup step needed afterward.

![The Console Roles page's new-role form, with a link out to External Role Sync and an empty-state message for a tenant with no roles yet](/img/screenshots/console-roles.png)

### Assigning members to a role

Rather than assigning roles one user at a time from each user's own page, **Console → Roles → (select a role) → Members** lets you work from the role's side: see everyone who currently has it, search your organization for someone to add, and remove someone directly from the list. This is the same underlying assignment as the per-user Roles & Access tab in [Managing Users](./user-management) — just entered from the opposite direction, useful when you're staffing up a role rather than auditing one person.

## Access Requests — letting people ask for a role

Besides an admin assigning roles directly, a signed-in person can ask for one themselves at their own **Request access** page (under their account menu), choosing from tenant-wide and app-specific roles they don't already hold, with an optional note explaining why. Nothing changes until an admin decides.

Not every role shows up there automatically — each role has its own **requestable** setting, found next to it on **Roles** / **App → Roles**: **Hidden** (the default — nobody can ask for it; an admin adds it directly), **Listed** (shown to everyone on Request access), **By link only** (invisible on the page itself, but requestable by anyone who opens a direct link to it — `?scope=&role=` — that someone with access shares), or **Visible to a tag** (shown only to people carrying a chosen [Relationship Tag](#relationship-tags)). A sensitive role is typically kept Hidden or By link only, so nobody even learns it exists until someone who already has it shares the link.

**Console → Access Requests** is the review queue: each pending request shows who's asking, which role (and which app, for an app-specific one), their note, and when they asked, with one-click **Approve** or **Decline** and an optional note of your own. Approving grants the role immediately, through the same path as assigning it directly from Roles or a user's own page — it's a normal role assignment from that point on, not a separate kind of grant. A badge next to **Access Requests** in the sidebar shows how many are waiting. Switch between **Pending**, **Approved** and **Declined** with the tabs at the top to see history.

An app that wants to offer its own "Request access" button can send someone straight to a specific role instead of the full picker. There's no API for an app to submit a request on someone's behalf — only the person themselves, signed in, can start one; see [Management API](../api-reference/management-api-reference#access-requests--manageaccessrequests) for the admin-side actions (list, approve, decline) available there, including to a named [app manager's](./app-managers) own access token, not just an organization-wide credential.

## Role Sync — pulling assignments from an external system

**Console → Role Sync** (titled **"External Role Sync"** on the page itself) lets you configure one or more independent **sources** that push role assignments into LoginLink automatically, instead of assigning everyone by hand — each with its own connector, its own target (tenant-wide or one app), and its own schedule if it has one:

- **Generic REST** — a connector you point at your own HR system, directory, or any REST endpoint that can return a user-to-role mapping; supports a manual "Sync now" as well as being run on a schedule.
- **Upload CSV** — a one-time file upload (columns: `role_name`, `description`, `user_email`), no ongoing connection — a one-shot import: upload a file, and the same run both applies the mapping and reports the result immediately.

Each source targets either your tenant-wide roles or one specific app's roles, so you can run, for example, a company-wide HR sync alongside a separate CSV import that only assigns roles within one internal tool. A sync run reports how many roles were newly created, how many already existed and were left alone, how many assignments were applied, and how many were skipped because no matching local user was found — so a partial or confusing sync is never silent.

A Generic REST source's "Sync now" is also available through the [Management API](../api-reference/management-api-reference#role-sync-sources--managerolesync) (`POST /api/v1/role-sync-sources/{id}/sync`), so the system on the other end can trigger a sync itself right after a change, rather than waiting for the next scheduled sweep.

![The External Role Sync page's empty state and "Add a sync source" form, with Generic REST and CSV Import as data source options](/img/screenshots/console-role-sync.png)

## Relationship Tags

**Console → Relationship Tags** is not about permissions — it's about **self-service policy**: what an account is allowed to do to *itself*, independent of any role it holds. Every organization starts with two seeded tags:

- **Public** — the default tag for someone who self-signs-up.
- **Enterprise** — the default tag for someone who's invited, with self-service account deletion turned off by default (appropriate for, say, an employee account your organization wants to control the offboarding of, rather than letting the employee erase it themselves).

Each tag carries two independent policy toggles, applied to every user holding that tag:

| Policy | Controls |
|---|---|
| **Self-service data export** | Whether the user can download their own data from their profile (on by default). |
| **Self-service account deletion** | Whether the user can erase their own account from their profile (on by default). |

The Relationship Tags page opens with an at-a-glance table: each tag, how many people hold it, whether it may export or delete its own data, and which apps it opens. A tag does **not** grant roles or permissions inside an app.

A tag is also a **group**:

- On an app's **Access** page, **Grant by group** lets in everyone with a tag (see [Apps & Connectors](./apps-and-connectors)).
- Tags can carry [Access Rules](./access-rules), so a sensitive group gets stricter sign-in rules the moment someone is tagged.

Accounts created directly by an admin get the tenant's "default for invites" tag, the same as an invited person. If some accounts have no tag (created before tags existed), the page shows a banner with a one-click **Give them this tag**; it never runs by itself.

You can add unlimited custom tags beyond the two seeded ones, and choose which tag is the default for self-signup versus for invited users independently — see [Onboarding & Membership](./onboarding-and-membership) for how a specific app can override the self-signup default further. Deleting a tag isn't supported — if a tag needs retiring, reassign its members to a different tag first.

## Related reading

- [Managing Users](./user-management) — per-user role assignment (Roles & Access tab) and identity basics.
- [Apps & Connectors](./apps-and-connectors) — app-specific roles and per-app self-signup tag overrides.
- [SCIM Provisioning](../automating-your-tenant/scim-provisioning) and [Management API](../automating-your-tenant/management-api) — the other two ways role assignments can be pushed in from outside, alongside Role Sync above.
