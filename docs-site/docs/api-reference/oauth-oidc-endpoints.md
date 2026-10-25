---
title: OAuth / OIDC Endpoints
---

# OAuth / OIDC Endpoints

Every endpoint below is relative to your tenant's issuer, e.g. `https://auth.yourtenant.com`.

## Discovery

| Method | Path | Description |
|---|---|---|
| `GET` | `/.well-known/openid-configuration` | Standard OIDC discovery document |
| `GET` | `/.well-known/jwks.json` | Public signing keys, for verifying access/ID tokens yourself |

Every organization also has its own scoped discovery document and key list at `{its issuer}/.well-known/openid-configuration` and `{its issuer}/.well-known/jwks.json` — `issuer` named in the document always equals the address it was fetched from, and the key list holds only that organization's own keys. See [Per-organization issuer](../self-hosting/issuer-and-reverse-proxy#per-organization-issuer) for how an organization's issuer is derived, and for **Strict issuer mode** — by default an organization's tokens validate against either its own issuer or the platform's shared one, indefinitely.

The discovery document also advertises `end_session_endpoint` (see [Signing out](#signing-out) below) and `prompt_values_supported: ["none", "login", "select_account", "consent"]`.

## Authorization Code flow

| Method | Path | Description |
|---|---|---|
| `GET` | `/authorize` | Starts the sign-in flow. Params: `client_id`, `redirect_uri`, `response_type=code`, `scope`, `state`, optional `code_challenge`/`code_challenge_method=S256` for PKCE, optional `resource` for an [API-audience token](../authentication/apis-resource-servers), optional `prompt` and `login_hint` (see below) |
| `POST` | `/token` | Exchanges a grant for tokens — see grant types below |
| `POST` | `/revoke` | Revokes a refresh or access token |
| `POST` | `/introspect` | Checks whether a token is currently active, per RFC 7662 |
| `GET` | `/userinfo` | Returns the signed-in user's claims, given a valid access token |
| `GET` | `/logout` | Ends the current browser session — see [Signing out](#signing-out) below |

### `prompt` and `login_hint`

`/authorize` accepts the standard OpenID Connect Core §3.1.2.1 values for `prompt`:

| Value | Behavior |
|---|---|
| `none` | Never shows UI. Completes silently if there's an active session and consent for this app, otherwise redirects straight back with `error=login_required` (no session) or `error=consent_required` (session, but no consent yet). |
| `login` | Always asks for credentials again, even with an active session — every known-account shortcut is skipped for this one request. |
| `select_account` | Always shows the account picker rather than silently continuing — this is LoginLink's default behavior on every sign-in regardless, so this value needs no special handling. |
| `consent` | Forces the consent screen to render even if already granted (pre-existing behavior). |

`login_hint` pre-fills the identifier field with a given email/username so a returning user doesn't have to retype it.

## Signing out

| Method | Path | Description |
|---|---|---|
| `GET` | `/logout` | Clears the current browser session. With no params, shows a confirmation page. |

`/logout` also implements [RP-Initiated Logout 1.0](https://openid.net/specs/openid-connect-rpinitiated-1_0.html) — pass any of the following to be redirected back to your app afterward:

| Param | Description |
|---|---|
| `id_token_hint` | A previously-issued ID token identifying the app (best-effort — an expired or invalid one is ignored, not an error) |
| `client_id` | Identifies the app directly; the authoritative way to name it |
| `post_logout_redirect_uri` | Where to send the user back to. Must exactly match one of the app's registered addresses (Console → your app → *Sign-out return addresses*, or `postLogoutRedirectUris` via the [Management API](management-api-reference)) |
| `state` | Echoed back as a query parameter on the redirect |

If `post_logout_redirect_uri` isn't registered or can't be resolved, `/logout` falls through to the ordinary confirmation page instead of erroring — the session is cleared either way.

## Grant types accepted by `/token`

| `grant_type` | Use case |
|---|---|
| `authorization_code` | Standard web/mobile sign-in flow, following `/authorize`. A confidential app's own backend can also add [Token Attributes](../authentication/token-attributes) here. |
| `client_credentials` | Machine-to-machine — see [Management API](../automating-your-tenant/management-api) |
| `refresh_token` | Exchange a refresh token for a new access token without re-prompting the user |
| `urn:ietf:params:oauth:grant-type:device_code` | Device Authorization Grant (RFC 8628) — see below |

`authorization_code`, `refresh_token` and `client_credentials` (not the device grant) accept an optional `resource` parameter (RFC 8707) to request a token addressed to a registered [API](../authentication/apis-resource-servers) instead of the calling app itself.

## Device Authorization Grant

For CLIs, TVs, and other input-constrained devices:

| Method | Path | Description |
|---|---|---|
| `POST` | `/device_authorization` | Starts the flow — returns a `device_code`, `user_code`, and a verification URL for the user to visit on a second device |
| `POST` | `/token` | Poll with `grant_type=urn:ietf:params:oauth:grant-type:device_code` until the user approves on the second device |

## Social / Enterprise connector endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/auth/{providerName}/start` | Redirects to the named social/OAuth provider (e.g. `/auth/google/start`) |
| `GET`, `POST` | `/auth/{providerName}/callback` | The provider's redirect back to LoginLink |
| `GET` | `/auth/Saml/start` | Starts an SP-initiated SAML sign-in |
| `POST` | `/auth/Saml/acs` | SAML Assertion Consumer Service — where your IdP posts the signed assertion |

See [Authentication Methods](../authentication/password-mfa) for how to enable each of these per tenant.
