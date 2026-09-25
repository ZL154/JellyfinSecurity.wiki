# Troubleshooting

---

## 🆘 Recovery — locked out

### Lost authenticator, but you have recovery codes
Sign in via `/TwoFactorAuth/Login`. In the code field, enter one of your recovery codes (format `XXXXX-XXXXX`). Click **Use a recovery code instead** if the authenticator field is showing.

### Lost authenticator AND recovery codes (admin reset)
SSH into the server and edit the user data file:
```
/config/plugins/configurations/TwoFactorAuth/users/{userId}.json
```
Set:
```json
"TotpEnabled": false,
"TotpVerified": false,
"EncryptedTotpSecret": null,
"RecoveryCodes": [],
"TrustedDevices": []
```
Restart Jellyfin. The user can log in normally and re-enroll.

### Locked out by an IP allowlist typo
Edit `/config/plugins/configurations/TwoFactorAuth/users/<your-guid>.json` and clear `IpAllowlistCidrs`, then restart.

---

## Plugin is breaking your server

Disable enforcement without uninstalling — edit:
```
/config/plugins/configurations/Jellyfin.Plugin.TwoFactorAuth.xml
```
Set:
```xml
<Enabled>false</Enabled>
```
Restart Jellyfin. All 2FA enforcement turns off and users can log in normally.

**Uninstalling or disabling the plugin (v2.6.3+):** accounts that a passkey, app password, or OIDC had moved onto the plugin's sign-in provider are automatically **handed back** to Jellyfin's own provider when you uninstall or disable the plugin from the dashboard, and reclaimed on the next start if you re-enable it. So a normal uninstall/disable no longer locks those accounts out.

**If the plugin cannot load at all** (its folder was deleted, or a build won't load), no plugin code can run to hand accounts back, so a locked-out account needs one of these:

- **Re-enable + restart** — set `"status": "Active"` in the plugin's `meta.json` (or re-enable it in the dashboard) and restart; on start it moves the accounts back.
- **Save the user's profile page** — Dashboard → Users → the account → **Save**. With only Jellyfin's default provider present, the page sends `Default` as the Authentication Provider, moving the account off the missing one.
- **Directly, with Jellyfin stopped** — set the user's `AuthenticationProviderId` back to `Jellyfin.Server.Implementations.Users.DefaultAuthenticationProvider` in the Jellyfin database (`jellyfin.db`, `Users` table) with a `sqlite3` update, then start Jellyfin.

---

## Behind SWAG / fail2ban: other services go offline after a 2FA login

> **Fixed at the source in v2.4.12 — on a current build you should not hit this.** Requests blocked pending 2FA now return **403**, not 401, and SWAG's default `nginx-unauthorized` jail only counts 401s, so a normal 2FA login no longer trips a ban ([issue #36](https://github.com/ZL154/JellyfinSecurity/issues/36)). The tuning below is only for builds older than v2.4.12, or a **custom** jail that also bans on 403.

**Symptoms (on builds older than v2.4.12):** Jellyfin works on the LAN; external access fails with `ERR_CONNECTION_REFUSED`; **other apps behind the same proxy also break**; brief recovery every ~10–15 min, then it fails again.

**Why:** on those older builds, a single legitimate login produced ~15 HTTP 401s in a few seconds (the plugin 401'd every post-login API call until 2FA completed). SWAG's default `nginx-unauthorized` fail2ban jail bans an IP after **5** 401s in 10 minutes — so one login trips it. What breaks depends on which IP fail2ban sees: Cloudflare's edge IP (all external traffic dies), the Docker bridge gateway (inter-container traffic dies), or the real client IP (only that user locked out). Since **v2.4.12** the blocked response is a **403**, which the default jail does not count, so this no longer happens on a current build.

**Fix** — drop into `/config/fail2ban/jail.d/jellyfin.local`:
```ini
[nginx-unauthorized]
maxretry = 30
findtime = 600
```
That raises the threshold to 30 401s in 10 min (~2× headroom over a normal login) while still catching real brute-force.

**Scale by user count** (behind a CDN, all users share one source IP from fail2ban's view):

| Users | Recommended `maxretry` |
|---|---|
| 1 (solo) | `30` |
| 2–3 | `50` |
| 4–6 | `100` |
| 10+ | `150` or `enabled = false` |

Restart SWAG (`docker restart swag`) after the change.

**Or disable the jail** (`[nginx-unauthorized]` → `enabled = false`) — you lose generic 401-burst protection for all apps behind SWAG, but the other SWAG jails still cover common brute-force vectors. Tracking: [issue #36](https://github.com/ZL154/JellyfinSecurity/issues/36).

---

## LAN bypass stopped working

If you pasted a broad RFC1918 range (e.g. `10.0.0.0/8`) into **Trusted Proxy CIDRs**, the SEC-H3 guard can't distinguish a stale-XFF proxy from a direct LAN client and refuses LAN bypass for everyone. List your proxy's *actual* address(es) instead. The refusal is logged at Information level on first hit per peer IP — check the Jellyfin log.

---

## Signed in successfully, then bounced straight back to the login page

> **Fixed in v2.5.21 (#137, #98).** If you complete a login — password + 2FA, or SSO — land on the home screen for a moment, then get thrown back to the sign-in page, update to v2.5.21. This was two separate bugs:
>
> 1. The browser-side "2FA pending" flag (which suppresses API calls during a challenge) was only cleared on the SSO path, so a password + 2FA login left it armed and it blocked the whole app's post-login startup, bouncing you back.
> 2. Stored credentials recorded the wrong connection mode, so Jellyfin Web resolved the server address to `undefined` and couldn't reconnect after landing.
>
> Both are fixed. A classic tell: it reproduces **externally / through a reverse proxy but not on the LAN** — because "Skip 2FA for LAN" means the flag was never set internally in the first place. Verified end-to-end through Cloudflare + a reverse proxy, including surviving a hard refresh. If you still see a bounce after updating and clearing your browser cache once, open an issue with the browser console output at the moment of the bounce.

---

## "We couldn't verify your Jellyfin session" on the Setup or 2FA page

> **Fixed in v2.5.21 (#144).** If the self-service **Two-Factor Authentication** page (or the 2FA challenge page) shows "We couldn't verify your Jellyfin session" and the "sign in on the main page" link just loops you back to a home page you're already signed into, and you serve Jellyfin under a **Base URL** (e.g. `https://host/jellyfin/`), update to v2.5.21. Your session was never the problem — the pages were calling the origin root (`https://host/Users/Me`) instead of your base path (`https://host/jellyfin/Users/Me`), which 404'd, and a failed `/Users/Me` is exactly what renders that panel. Both pages are now Base-URL aware.

---

## "Failed to load details" in the admin Users tab

> **Fixed in v2.5.21 (#156).** If clicking **▸ details** on a user in the plugin's Users tab shows "Failed to load details", update to v2.5.21. The panel was reading the step-up-gated per-user *export* endpoint, so on any server with step-up authentication enabled it always came back 403. It now reads a dedicated summary endpoint (device labels + dates only) that needs no step-up. The per-user **Export** button now prompts for a step-up code instead of silently doing nothing.

---

## Chromium console: `Permissions-Policy` errors and a `sync-xhr` violation

If you deployed the `Permissions-Policy` header from Jellyfin's [official nginx example](https://jellyfin.org/docs/general/post-install/networking/reverse-proxy/nginx#https-config-example), Chromium logs a few things:

- **`Unrecognized feature: 'ambient-light-sensor' / 'battery' / 'document-domain' / 'interest-cohort'`** — harmless. Those features were removed from the spec, so Chromium warns and ignores them. Drop them from the header to silence the noise.
- **`[Violation] … Synchronous requests are disabled by permissions policy`** — **this is not from Jellyfin Security.** The plugin issues no synchronous `XMLHttpRequest` anywhere (everything uses `fetch()`), so you can keep the strict `sync-xhr=()` baseline. As of **v2.5.21** the plugin no longer decorates synchronous XHR at all, so the violation's stack trace now points at the plugin that actually makes the sync call — look at the frame just **above** `inject.js` (commonly another dashboard plugin's bundled jQuery `$.ajax({async:false})`). Report it to that plugin, or relax the header to `sync-xhr=(self)` for that deployment if you need it working in the meantime.

---

## OIDC sign-in bounces back to the login page

> **v2.5.21 fixed the most common cause of this** — a *successful* SSO sign-in that landed you back on the login page anyway (see the section below on the post-2FA/SSO bounce). If your sign-in is genuinely being **refused**, read on.

> **v2.5.11:** a refused sign-in now shows a clear reason on the login page (a red toast) instead of silently bouncing — "No matching Jellyfin account…", "…isn't in a group allowed…", "requires MFA…", etc. Read the toast first; the cases below explain each.

- **`redirect_uri_mismatch` at the IdP** — the registered redirect URI doesn't match the plugin's. The provider list shows the exact URL; the `<slug>` comes from the Display name. See [OIDC / SSO → step 3](OIDC-SSO#setting-up-a-google-provider-walkthrough).
- **"No matching Jellyfin account"** — no SSO link yet and the IdP email isn't on a Jellyfin user. Set the user's email in the Users tab (or let it auto-fill — see [OIDC / SSO](OIDC-SSO)), or sign in with a password once and link the provider from the Setup page.
- **Signs you into the wrong / always-the-same user, or "email is on more than one account"** — the email is configured on more than one Jellyfin user, or a stray `SsoLink` exists. Make the email unique in the Users tab. *(v2.5.11 also ignores stale email records left by **deleted** accounts, which previously caused a phantom duplicate that blocked the surviving user.)*
- **Private/LAN IdP rejected** — enable **Allow private / VPN / LAN endpoints** on that provider (see [OIDC / SSO](OIDC-SSO#oidc-private--vpn--lan-endpoints-v257)).

---

## Google sign-in fails on the Android app ("disallowed_useragent")

> **v2.5.12.** Google blocks its OAuth consent screen inside an app's embedded WebView ("Use secure browsers" policy → `Error 403: disallowed_useragent`). The plugin tries to hand the sign-in off to your phone's real browser, but some app builds don't expose a working external-browser bridge, so the consent can end up loading inside the WebView.

**Workaround that always works:** when you tap the SSO button in the app, a small dialog appears with **"Open sign-in in browser"** and **"Copy sign-in link."** Tap **Copy sign-in link**, paste it into **Chrome** (or your default browser), finish the sign-in there, then switch back to the Jellyfin app — it completes automatically.

This only affects the *native app's* in-app browser; desktop and mobile web browsers use the normal redirect and aren't affected.

---

## 2FA / SSO buttons or the Security sidebar are missing on Android or mobile web

The Android app and mobile browsers can retain Jellyfin's web shell from before the plugin was installed or upgraded. The plugin now prevents its patched `index.html` from being cached, but an older shell already stored on a device may still need one manual refresh:

1. **Official Android app:** force-stop Jellyfin, then clear the app's **cache** (not its storage/data) and reopen it.
2. **Mobile browser:** close every Jellyfin tab, reopen the exact Jellyfin URL, and perform a hard reload. A private/incognito tab is a quick way to confirm whether local cache is involved.
3. If Jellyfin uses a Base URL such as `/jellyfin`, open that full URL, for example `https://media.example.com/jellyfin`.
4. Open `<your Jellyfin URL>/TwoFactorAuth/inject` in the same browser. It should return JavaScript, not a 404 or proxy error.
5. If you use nginx, Cloudflare, or another reverse proxy, do not cache `/web/index.html`, `/web/`, or `/TwoFactorAuth/*`.

After one successful refresh, the login buttons and **Two-Factor Auth** dashboard entry should appear normally. Clearing the full app storage is not normally required and will sign the device out.

---

## SSO sign-in fails with "Sign-in token could not be verified"

> **v2.5.21 makes this much rarer, and when it does happen it now tells you why.** Instead of one generic message, a failed SSO sign-in now names the actual cause — expired IdP certificate, signing-key mismatch, wrong Client ID, clock drift, or an unsupported signing algorithm — on the login page. Follow what it says; the full technical detail is in the Jellyfin server log.

Two v2.5.21 changes are worth knowing about:

**Expired signing certificates no longer block sign-in.** Authentik generates a self-signed signing certificate that expires after a year and does not rotate it automatically. Earlier versions rejected the token once that certificate lapsed (`IDX10249`), even though the signature itself was still valid — an outage with no security benefit, since the plugin fetches the JWKS over TLS from your issuer's own discovery endpoint and *that* is the trust anchor, not the certificate's validity window. The signature is still fully verified on every sign-in; only the certificate's expiry date is no longer treated as fatal. You should still renew it (**System → Certificates** in Authentik), but a lapsed certificate will not lock your users out.

**If the error mentions the signing algorithm**, the provider is signing with HMAC (`HS256`) rather than a key pair — in Authentik that means the provider has no **Signing Key** selected. Pick an RSA certificate there. The plugin accepts the standard asymmetric OIDC algorithms (RS256/384/512, ES256/384/512, PS256/384/512) and deliberately refuses HMAC and `none` (that allowlist closes the RS256→HS256 algorithm-confusion attack, so it isn't configurable).

**If the error names `RSA-OAEP-256`** (or another `RSA-OAEP*`, `*KW`, `dir`, or `ECDH-ES*` algorithm), it's the opposite problem, and the "algorithm not accepted" wording is misleading: those are *token-encryption* algorithms, not signing ones. Your provider is **encrypting** the ID token (returning a JWE) instead of only signing it, and the plugin verifies a *signed* token rather than decrypting one. In Authentik this happens when the provider's **Encryption Key** is set:

- **Applications → Providers →** your provider **→ Edit → Advanced protocol settings**.
- Keep the **Signing Key** (an RS256 certificate).
- Set the **Encryption Key** to blank / `---------`, then save and sign in again.

Creating or importing a new key pair won't help — the issue is that ID-token encryption is turned on at all, not which key is used. (Encrypting the ID token to a key only the provider holds also means no OIDC client could ever decrypt it; the exchange is already protected by TLS and the token is validated server-side, so signing alone is the norm.) *This case reports as the generic "Only RS\*/ES\*/PS\* are accepted" on v2.6.0 and earlier; a later release names it explicitly ([Discussion #188](https://github.com/ZL154/JellyfinSecurity/discussions/188)).*

If you changed or rotated the signing key and sign-in still fails, restart Jellyfin so the JWKS cache picks up the new key. See Authentik's [certificate management](https://docs.goauthentik.io/sys-mgmt/certificates/) and [OAuth2/OIDC provider](https://docs.goauthentik.io/add-secure-apps/providers/oauth2/) documentation.

---

## Sessions get 403'd after a container restart

Fixed in v2.5.7 (#52) — verified-token hashes now persist to `verified_tokens.json` and are reloaded on startup. After the first successful login following an upgrade, the log shows `[2FA] Loaded N verified-token hashes from …`. If you still see it on older versions, upgrade.

---

## Web UI renders as random characters / mojibake

Fixed in v1.4.2 — the index-injection middleware was mis-handling gzipped `/web/index.html`. Upgrade. If you're on a CDN, also ensure `inject.js` isn't pinned by cache (it's served `Cache-Control: no-store`).

---

## Native app (Tizen / Smart TV) can't sign in behind a proxy

Fixed in v1.4.1 — the enforcement middleware now reads `SessionInfo.DeviceId` from the auth response when request headers don't carry one, and normalizes Tizen webview device IDs across app restarts. Upgrade; no re-pair needed.

---

Still stuck? [Open an issue](https://github.com/ZL154/JellyfinSecurity/issues) with your Jellyfin version, plugin version, deployment (Docker / bare metal), and reverse-proxy setup.
