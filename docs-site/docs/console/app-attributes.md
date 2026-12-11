---
title: App Attributes
---

# App Attributes

An app attribute is an **admin-set fact about a person's use of one app** — something your app needs to know to decide what to show someone, that isn't itself a permission. The usual example is a *persona*: two people can both hold the "Writer" role in the same database app, but one should see the Accounts dashboard and the other Sales. A persona isn't a role (that way lies "Writer-Accounts", "Writer-Sales", …) and it isn't the person's own profile data either — it's the organization's own call, made about that one app, the same way a role is.

| Question | Answered by | Who decides, who keeps it |
|---|---|---|
| What may this person do? | A [role](./apps-and-connectors#per-app-roles) | The organization decides; LoginLink keeps it |
| Which screens/data does this person get? | An **app attribute** | The organization decides; LoginLink keeps it (this page) |
| What do those screens actually look like? | Your app's own layout | Entirely your app's own concern — LoginLink never sees or interprets a value |

This is the same boundary LoginLink already keeps for roles: it stores names, values, and who holds them, and never interprets what they mean.

## Defining an attribute

**App → Attributes → New attribute**:

- **Key** — lowercase, starts with a letter, up to 40 characters (`^[a-z][a-z0-9_]{0,39}$`); can't collide with a [token attribute](../authentication/token-attributes) or [custom field](./identifiers-and-custom-fields) name, or a reserved claim.
- **Label** — the human-readable name shown in Console.
- **Type** — **Single select** (a person holds at most one value) or **Multi-select** (any number).
- **Values** — the fixed list someone can be given, each with its own short value and a display label. There's no free-form text value: a fixed list is what lets admins pick from a drop-down and keeps the token small — see [Unchanged](#what-this-is-not) below.
- **Description** — optional, shown as help text.

Renaming the label or adding/removing values is always available by editing the attribute again.

## Giving and removing a person's values

**Console → User → that app's section** shows its roles and its attributes side by side — add or remove a value with a click, the same interaction as role assignment. Values are checked against the attribute's own list (Single select accepts at most one). An [app manager](./app-managers) may do this for apps they manage, exactly as they can for roles.

Removing a value, or deleting the whole attribute, that one or more people currently hold is refused with a count ("3 people have Accounts — remove it from them too?") unless you confirm clearing it from them too. Deleting the app removes its attributes along with everything else.

The person themselves sees their own values listed read-only on their profile — they can never set these, only an admin (or an app manager) can.

## Delivered in the app's access token

Access tokens issued for that app carry **`app_attributes`**, an object holding only that app's own attributes that this person currently has a value for:

```json
"app_attributes": { "personas": ["accounts", "sales"] }
```

- Multi-select → a JSON array; Single select → a plain string.
- Omitted entirely if the person holds nothing for this app — an app with no attributes defined issues a byte-identical token to before this feature existed.
- **No consent screen** — like roles, this is the organization's own assignment, not something the person approves. (Compare the person's *own* profile data, delivered only through OIDC scopes and consent — see [Token Attributes](../authentication/token-attributes).)
- **Not narrowed by a [resource-server/API token](../authentication/apis-resource-servers)** — a `resource=` token carries the same `app_attributes` the app's own token would.
- Carried in that app's `/userinfo` and token introspection too; never in the ID token.
- Limits: at most 10 attributes per app, at most 20 values each.
- A change takes effect at the person's next token issue or refresh — the same timing as a role change.

## Events and audit

Webhooks `app_attribute.created` / `updated` / `deleted` (definition changes) and `app_attribute.assigned` / `unassigned` (a person's values becoming non-empty or empty) — see the [full event catalog](../webhooks/overview#full-event-catalog). Every change is audited in Console the same way a role change is.

## What this is not

- Not a role, and never gives or implies one — a persona never grants access, a role never grants a persona.
- Not the person's own profile data (name, phone, a field they typed themselves) — that's [custom fields](./identifiers-and-custom-fields), unchanged, still consent-gated and delivered via `/userinfo` scopes.
- No free-form JSON value — a fixed list only, so it stays something an admin can see, pick from, and keep small in a token.
- No default value and no "preferred" value stored here — if your app wants an "everyone gets this by default" behavior, that default lives in your app, not in LoginLink.

## Related reading

- [App Managers](./app-managers) — delegating who may set these on one app
- [Apps & Connectors](./apps-and-connectors#per-app-roles) — roles, and the `app_roles` claim
- [Token Attributes](../authentication/token-attributes) and [Identifiers & Custom Fields](./identifiers-and-custom-fields) — the person's-own-data side of this boundary
- [Management API Reference](../api-reference/management-api-reference#app-attributes--manageappattributes) — the full endpoint list
