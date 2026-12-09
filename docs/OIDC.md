# Sign in with authentik (OIDC)

Everything a project needs to use the homelab SSO. Issuer host: `https://auth.hilberer.dev`. Every application in authentik has its own **slug** and therefore its own issuer URL.

## Endpoints

| What | URL |
|------|-----|
| Discovery (use this if the library supports it) | `https://auth.hilberer.dev/application/o/<slug>/.well-known/openid-configuration` |
| Issuer | `https://auth.hilberer.dev/application/o/<slug>/` |
| Authorization | `https://auth.hilberer.dev/application/o/authorize/` |
| Token | `https://auth.hilberer.dev/application/o/token/` |
| User info | `https://auth.hilberer.dev/application/o/userinfo/` |
| JWKS (token signature keys) | `https://auth.hilberer.dev/application/o/<slug>/jwks/` |
| End session (logout) | `https://auth.hilberer.dev/application/o/<slug>/end-session/` |
| Token introspection | `https://auth.hilberer.dev/application/o/introspect/` |

Authorization, token, user info and introspection are shared by all applications; the issuer, JWKS and end-session URLs contain the slug.

## Settings for the client

| Setting | Value |
|---------|-------|
| Grant type | Authorization code (with PKCE for single-page apps and mobile apps) |
| Client type | `confidential` with a client secret for server-side apps, `public` for SPAs |
| Scopes | `openid profile email` (add `groups` to receive group membership, `offline_access` for refresh tokens) |
| Redirect URI | The callback URL of the project, registered exactly (strict match) |
| Token signing | RS256 with the key of authentik; verify with the JWKS URL |

## Claims

| Claim | Meaning |
|-------|---------|
| `sub` | Stable user id (hash of the user id; use it as the key for the account) |
| `preferred_username` | Login name |
| `name`, `given_name`, `family_name` | Display name |
| `email`, `email_verified` | Email address |
| `groups` | Names of the authentik groups of the user (scope `groups`) |

Use groups for authorisation, for example a group `<project>-admins` mapped to the admin role of the project.

## Register a new project

1. In authentik (https://auth.hilberer.dev) go to **Applications → Create with Provider**. Or use a blueprint: copy `blueprints/example-oidc-app.yaml.example` to `blueprints/<project>.yaml`, edit slug, name and redirect URIs, provide the secret as environment variable, and commit; the deploy applies it.
2. Choose **OAuth2/OpenID Provider**, authorization flow `default-provider-authorization-implicit-consent` (no consent screen for own apps) or `...-explicit-consent`.
3. Set the redirect URI(s) and the signing key (`authentik Self-signed Certificate`).
4. Copy **Client ID** and **Client Secret** into the project's own `.env`; never into git.
5. Restrict who may use the app under the application's **Policy / Group / User Bindings**.
6. In the project configure the issuer (`https://auth.hilberer.dev/application/o/<slug>/`) or the discovery URL.

## Reaching authentik from another container on the Pi

Containers on the Pi do not resolve `*.hilberer.dev` (the Pi's own resolver is the router). Add to the service in its compose file:

```yaml
extra_hosts:
  - "auth.hilberer.dev:host-gateway"
```

The request then reaches Caddy on port 443 of the host; the certificate (`*.hilberer.dev`) is valid, so no TLS workaround is needed. Browsers use the normal DNS (CoreDNS or the router's setting) and need nothing.

## Checks

```bash
curl -s https://auth.hilberer.dev/application/o/<slug>/.well-known/openid-configuration | jq .issuer
```
