# OIDC / SSO sign-in

Let users sign in with Google / Microsoft / Authelia / Authentik / Keycloak / PocketID / Cloudflare Access / any OIDC-compliant IdP instead of (or alongside) a Jellyfin password. Password-less accounts work too — SSO replaces the password.

The plugin does PKCE (S256), id_token signature + issuer + audience + nonce validation, optional AMR-based IdP-MFA enforcement, and optional group allowlists. See the [📸 Screenshots](Screenshots) page for the Sign-in Methods UI.

---

## How a user is matched on sign-in

When someone signs in via OIDC, the plugin resolves them in this order:

1. **Existing SSO link** on a Jellyfin user (matched by the IdP's stable `sub`) → signs in.
2. A **verified email** returned by the IdP matches a per-user email configured in the plugin → signs in and links for next time.
   - Refused if the email matches **more than one** Jellyfin user (ambiguous).
   - An **administrator** is never resolved or auto-linked by email — admins must link OIDC explicitly from their Setup page (matched by the immutable `sub`).
3. If **Link existing users by matching username** or the broader **Auto-create users** permission is enabled, an exact username match may link one non-admin Jellyfin user.
   - Off by default. Ambiguous matches, a different subject already linked to the user, or the same subject linked elsewhere are refused.
4. **Auto-create** is enabled + nothing matched → a new Jellyfin account is created.
5. Nothing matched + auto-create off → sign-in refused with "No Jellyfin user matched".

---

## Setting up a Google provider (walkthrough)

### 1. Register a Google OAuth client
1. [Google Cloud Console](https://console.cloud.google.com) → create or pick a project.
2. **OAuth consent screen** → External → fill App name / support email → add your Gmail as a test user → Finish.
3. **Credentials** → **+ Create credentials** → **OAuth client ID** → **Web application**.
4. Leave **Authorised redirect URIs** open for now — you'll paste the exact URL in step 3.
5. Save. Copy the **Client ID** + **Client secret**.

### 2. Add the provider in Jellyfin
1. Jellyfin admin → **Jellyfin Security** → **Sign-in Methods** tab → "Add provider…".
2. Preset: **Google**. Paste Client ID + Secret. **Username claim:** `email`. Save.

### 3. Register the redirect URI back at Google
After saving, the provider list shows the **exact `redirect_uri`** to register:
```
https://YOUR-JELLYFIN-HOSTNAME/TwoFactorAuth/Oidc/Callback/<slug>
```
`<slug>` is derived from the **Display name** (e.g. *Google* → `google`, *Login with Google* → `login-with-google`). Go to **Google Cloud Console → Credentials → your OAuth client → add this exact URL** to Authorised redirect URIs and save.

> If the slug doesn't match what's registered, the IdP returns `redirect_uri_mismatch` and sign-in fails (issue #28). New providers default to `ForceHttps=true` so the callback is `https://` behind a TLS-terminating proxy.

### 4. Make sure each user has their email configured
- Each user sets their email on the Setup page (`/TwoFactorAuth/Setup`), **or**
- admin fills it in **Jellyfin Security → Users** tab's email column (press Tab to save).

### 5. Done
Sign out — the login page now shows a "Sign in with Google" button. Click → Google consent → bridge page → signed in.

> **On the native mobile app:** the consent has to open in your phone's real browser, because Google rejects its login screen inside an app WebView (`disallowed_useragent`). The app shows a dialog with **"Copy sign-in link"** as a guaranteed path if the in-app browser is blocked — see [Troubleshooting → Google sign-in fails on the Android app](Troubleshooting#google-sign-in-fails-on-the-android-app-disallowed_useragent). *(v2.5.12)*

---

## Other providers

| Preset | Discovery auto-filled | Notes |
|---|---|---|
| Google | ✅ | Username claim: `email` |
| Microsoft / Entra | ✅ | Replace `common` in the discovery URL with your tenant ID for single-tenant apps |
| Apple | ✅ | Returns email only on first sign-in; no `email_verified` claim |
| Authelia | — | Paste `https://authelia.domain/.well-known/openid-configuration` |
| Authentik | — | Copy the discovery URL from the provider details in Authentik admin; see [SSO verification failures & expired signing certificates](Troubleshooting#sso-sign-in-fails-with-sign-in-token-could-not-be-verified) |
| Keycloak | — | `https://keycloak.domain/realms/<realm>/.well-known/openid-configuration` |
| PocketID | — | `https://pocketid.domain/.well-known/openid-configuration` |
| Cloudflare Access | — | discovery URL ends `/cdn-cgi/access/sso/oidc/<app-id>/.well-known/openid-configuration` |
| GitHub / Discord | ❌ | OAuth2 only, not OIDC — not supported |

---

## Per-provider options

- **Allowed groups** — sign-in refused unless the IdP's `groups`/`roles` claim contains at least one of these.
- **Require IdP MFA** — refuses sign-in unless the id_token's `amr` claim indicates MFA (`mfa`, `hwk`, `otp`, `sca`).
- **Auto-create users** — creates a Jellyfin account for unmatched IdP identities. **Only enable for IdPs where you trust everyone with an account** (not public Google).
- **Link existing users by matching username** *(v2.5.20, default off)* — after stable-subject and verified-email matching, allow an exact username match for one non-admin user without enabling account creation. The broader **Auto-create users** permission also allows this pre-existing-user match for upgrade compatibility. Ambiguous and conflicting matches are refused.
- **Skip plugin 2FA** — default ON; the IdP already authenticated. Disable for belt-and-braces.
- **Email claim** *(v2.5.11)* — the claim holding the user's email (default `email`); override only for IdPs that use a custom claim such as `internal_email`. Used for email-matching and the auto-fill below.
- **Fill email from the IdP** *(v2.5.11, default on)* — on sign-in, copy the IdP email into the Jellyfin user's email field (used for email OTP and shown in the Users tab) when it isn't already set. A manually-entered email is never overwritten.
- **Login button text + icon** *(v2.5.11)* — customise the button label and a logo (https / `data:` image URL) per provider, instead of the default "Sign in with {name}".
- **Always show the account chooser** — adds `prompt=select_account` so the IdP shows its account picker instead of silently reusing an already-signed-in IdP account. Useful on shared machines / multi-account households.
- **Don't force re-authentication (`prompt=login`)** *(v2.5.19, default off)* — compatibility switch for IdPs such as Authentik that reject `prompt=login`. Leave it off unless needed because fresh re-authentication protects account-link, step-up, and onboarding validation flows.
- **Force password setup on first sign-in** — for auto-created users, require a local Jellyfin password before continuing. The page names the account, enforces the configured minimum length and optional uppercase/lowercase/digit/symbol rules, revalidates the live IdP session, and requires a short-lived single-use proof. **Cancel and sign out** revokes the temporary Jellyfin session; an unfinished newly-created account is removed, while an existing account is never deleted.
- **Allow private / VPN / LAN endpoints** *(Advanced, default off)* — see below.

---

## RP-initiated logout — sign out at the provider too (#170, v2.5.22)

By default, signing out of Jellyfin ends only the *Jellyfin* session. The session at your identity provider stays live, so clicking "Sign in with …" walks straight back in with no prompt — the user has not really signed out of anything.

**Enable:** Sign-in Methods → your provider → **End the provider session on sign-out**. Off by default.

Optionally set a **return URL** to come back to after the provider's sign-out screen. Leave it empty unless you have registered that exact URL as a `post_logout_redirect_uri` on the provider — most providers reject the whole sign-out request when it carries an unregistered one.

**Requirements and limits**

- The provider must publish an `end_session_endpoint` in its discovery document. **Keycloak (>= 18) and Authentik do. Google does not** — with a Google provider the toggle has no effect and sign-out behaves exactly as before. That is intended graceful degradation, not a bug.
- Only browser sign-ins participate. The native-app webview flow (#64) keeps the standard local sign-out.
- Every failure path — provider unreachable, no `end_session_endpoint`, provider since disabled — lands on the normal Jellyfin login page rather than an error. Someone who clicked *Sign out* should never end up looking at a stack trace.
- No `id_token_hint` is sent. The plugin does not retain an id_token past verification, and storing one purely to hint a logout would mean holding a credential-shaped artifact at rest for the life of every SSO session. RP-Initiated Logout 1.0 makes it RECOMMENDED rather than REQUIRED, and accepts `client_id` with `post_logout_redirect_uri` instead.

---

## Role-based library access (#65)

Map each IdP group/role to the libraries it grants. On sign-in, a user's enabled libraries become the **union** of all libraries granted by their matched roles, and "Enable all libraries" is turned off.

- Per-provider, with an admin-UI editor that lists your libraries.
- Works only with IdPs that send a `groups`/`roles` claim — **Authentik, Authelia, Keycloak**, and similar. **Google does not send groups.**
- Administrators are never restricted.

**Setup:** Sign-in Methods → edit provider → enable **Apply role → library access** → add `Role → Library` rows using the picker.

---

## Profile-picture sync (#66)

Optionally copy the IdP profile picture into the Jellyfin avatar on sign-in.

- Per-provider; reads the standard `picture` claim (overridable).
- Fetched through the same SSRF egress guard as the other IdP calls, content-type-restricted and size-capped.
- Skips the fetch when the picture URL is unchanged since last sync.

**Setup:** edit provider → enable **Sync profile picture** → (optional) set a custom **Picture claim**.

---

## OIDC step-up for users (v2.5.7)

Users whose only factor is OIDC can satisfy the [hardened self-service step-up](Account-Protection#hardened-self-service-factor-changes) by re-authenticating to a linked IdP in a popup.

- The step-up modal shows a "🌐 Verify with *ProviderName*" button per linked IdP.
- The popup opens with `prompt=login` so the IdP must actually re-authenticate (silent SSO is rejected).
- The IdP-returned `sub` must match the user's stored `SsoLink` — signing into a *different* IdP account doesn't grant step-up.
- The state token is single-use, 10-minute TTL, bound to the user + provider; the `postMessage` target is restricted to `window.location.origin`.

---

## Hide built-in 2FA / Passkey login buttons (v2.5.7)

For OIDC-only deployments. Two independent toggles in **Settings → Hardening**:

- **Hide the "Sign in with Two-Factor Authentication" button**.
- **Hide the "Sign in with passkey" button**.

Configured OIDC provider buttons stay visible regardless.

> ⚠ `/TwoFactorAuth/Login` still works by direct URL even with both hidden — so you don't lock yourself out if the IdP becomes unreachable.

---

## OIDC private / VPN / LAN endpoints (v2.5.7)

Point the plugin at an IdP on a private network (Tailscale, WireGuard, LAN-only Authentik/Authelia/PocketID). Without this, the SSRF guard rejects any discovery URL resolving to an RFC1918 / loopback / link-local address or using plain `http`.

- **Setting:** per-provider, OIDC edit form → **Allow private / VPN / LAN endpoints** (Advanced, default off).
- **Granularity:** per-provider. A public Google and a private Authentik coexist — Google keeps the strict guard, Authentik gets the bypass.

> ⚠ **Trade-off:** if a bypassed provider's discovery URL is tampered with, an attacker could pivot the plugin into internal services (cloud metadata at `169.254.169.254`, internal admin APIs, the Docker socket). Only enable for IdPs you intentionally host on private networks where the network boundary *is* the security boundary.

## Sign in on a TV / keyboard-less device (v2.6.2)

A smart TV usually can't open a browser and has no keyboard, so the normal "open the sign-in link" and "copy the link" ways out of the OIDC prompt are dead ends there. The sign-in prompt now also shows a **QR code** of the authorize URL: scan it with your phone, finish the consent there, and the TV (which keeps polling) is signed in. This is a device flow, so the QR is a convenience on top of a flow that already works; a client that ignores it behaves exactly as before.

- **Optional "remember this device":** turn on **Pair device on second-screen approval** (Settings, off by default) and a device that completed sign-in this way is remembered in that user's paired devices. It only waives 2FA on later logins if you have **also** enabled the bare-device-id bypass, so it feeds an existing opt-in path rather than creating a new one, and the paired device is visible and revocable in the admin **Pairings** / **Trusted Devices** view.

## Public base URL (v2.6.2)

The links the plugin hands to someone else — the OIDC `redirect_uri` an IdP has registered, the pairing QR a phone scans, the password-reset email link — are derived from the incoming request. That is correct behind a reverse proxy (the forwarded headers carry the public name), but wrong for a client that reaches Jellyfin directly on the LAN: a TV connects to `192.168.x.y`, no proxy is in the path, and the link comes out pointing at that private address, which the IdP rejects and a phone off-network can't open.

- **Setting:** **Public base URL** (plugin Settings). Set it to how the outside world reaches Jellyfin, e.g. `https://jellyfin.example.com` or `https://host/jellyfin`.
- **Empty by default:** with nothing set, the plugin falls back to Jellyfin's own **published server URI** (Dashboard → Networking) if you've set one, and otherwise keeps the previous request-derived behaviour. So most setups that already publish a domain need no new configuration.
- **Safety:** the value comes only from this admin setting (or Jellyfin's config), never from a request header, so a client can't poison it. A malformed value is refused rather than reflected into a redirect.
