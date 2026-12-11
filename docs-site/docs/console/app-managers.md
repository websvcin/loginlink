---
title: Per-App Managers & Attributes
---

# Per-App Managers & Attributes

Two related features for an organization running several independent apps under one tenant — most commonly, **one app per database** or per product area, each with its own roles, its own access, and its own admin. Both are additive: an app that doesn't use either behaves exactly as it always has.

## The model: one app per database

Instead of one role vocabulary shared across everything, each app (for example "Acme · HR DB", "Acme · Sales DB") owns its own roles, its own [access](./apps-and-connectors#per-app-access-restriction), and its own [Access Rules](./access-rules) — and, with this feature, its own delegated admins. Nobody outside an app's managers needs organization-admin rights just to add a Writer to one database; nobody is let into a database's app, or even sees that it exists, until they hold a role in it.

What this model uses, already built independent of this page: per-app roles ([Apps & Connectors](./apps-and-connectors#per-app-roles)); the **"Only people with a role in this app"** access mode; per-app Access Rules; [role access requests](./roles-and-relationships#access-requests--letting-people-ask-for-a-role) with the **By link only** / **Visible to a tag** visibility; [End access now](./user-management#end-access-now); webhooks `app_access.granted/revoked`, `role.assigned/revoked`, `user.access_ended`, `access_request.*`.

What's new here: app managers (this page) and [app attributes](./app-attributes) (personas and similar admin-set facts).

## App managers — delegated administration of one app

**App → Managers** lists everyone a tenant admin has named as a manager of that one app — search any user in your organization by name or email (up to 20 results at a time) and add them, or remove an existing manager. There's no separate manager "role" or sign-in experience: a manager is a completely ordinary user who happens to be allowed extra actions, scoped to this one app, when they call the Management API with their own access token.

A manager may, **for that app only**:

- Give and remove the app's own roles, and see who holds them.
- List, approve, and decline [access requests](./roles-and-relationships#access-requests--letting-people-ask-for-a-role) for it.
- Change its [Access Rules](./access-rules) and its access mode (open / restricted / role-holders).

A manager may **not** touch redirect URIs, the client secret, connectors, or anything on another app — managing one app never implies managing any other, and an organization admin still has every one of these abilities on every app besides.

### How MyDash (or any integrator) uses this

There's no separate "manager" endpoint to call — a manager simply signs in to whatever app they already use, and that app calls the Management API [exactly as it would with an organization key](../automating-your-tenant/management-api), but with **the manager's own access token** instead. LoginLink checks, per call, that the signed-in person is actually a manager of the specific app the request names; everyone else gets the same `insufficient_scope` / `403` an organization key without the capability would get. See the [Management API Reference](../api-reference/management-api-reference#roles--manageroles) for which endpoints accept a manager's token this way.

## Done when

- A manager added to "Acme · HR DB" can, with their own token, add and remove that app's roles, and list/approve/decline its access requests — and gets a normal `403` the moment they try the same against any other app.
- Removing someone as a manager takes effect on their very next call — there's no session or token to separately revoke, since the check happens live against `app_managers` on every request.
- An app with no managers configured behaves exactly as before this feature existed: only an organization key can manage it.

## Related reading

- [Apps & Connectors](./apps-and-connectors) — per-app roles, access modes, and the `app_roles` claim this model depends on
- [App Attributes](./app-attributes) — the companion feature for admin-set facts like personas, scoped the same way
- [Roles & Relationships](./roles-and-relationships) — access requests and their visibility settings
- [Management API Reference](../api-reference/management-api-reference) — the exact endpoints a manager's token can call
