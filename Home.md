# 🔐 Jellyfin Security — Wiki

Comprehensive authentication and hardening for Jellyfin: TOTP, passkeys, email OTP, **OIDC/SSO sign-in**, brute-force IP banning, impossible-travel detection, per-user IP allowlist, device pairing, trusted-browser cookies, and a full audit log — all from one plugin.

> This wiki is the **task-oriented guide**. For the full feature list, security posture, changelog, and project info, see the [README](https://github.com/ZL154/JellyfinSecurity#readme). Per-version release notes live in [Releases](https://github.com/ZL154/JellyfinSecurity/releases). See the **[📸 Screenshots](Screenshots)** page for a visual tour of the UI.

---

## 📖 Guides

| Page | What's inside |
|---|---|
| **[📸 Screenshots](Screenshots)** | A visual tour — dashboard, login, 2FA enrollment, admin tools, and 8-language i18n |
| **[Features](Features)** | The complete feature list — factors, OIDC, enforcement, account protection, admin tools, i18n |
| **[Installation](Installation)** | Catalogue install, build from source, manual install, plugin paths by OS |
| **[First-Time Setup](First-Time-Setup)** | Admin setup, enrolling in 2FA, passkeys, native apps & TVs |
| **[OIDC / SSO](OIDC-SSO)** | Google walkthrough, other providers, role→library access, picture sync, account chooser, step-up |
| **[Account Protection](Account-Protection)** | Account lockout, brute-force IP banning, impossible-travel, IP allowlist, empty-password gate |
| **[Admin Guide](Admin-Guide)** | The 5 dashboard tabs, settings reference, security score, encrypted config export |
| **[Email / SMTP](Email-SMTP)** | SMTP setup for email OTP (Gmail + generic relay) |
| **[Architecture & Security Model](Architecture)** | Middleware pipeline, persistent state, threat model, API endpoints, limitations |
| **[Troubleshooting](Troubleshooting)** | Locked out, mobile cache/sidebar repair, Authentik signing certificates, SWAG/fail2ban, disabling the plugin |

---

## ⚡ How it works

1. Each user opts into 2FA via `/TwoFactorAuth/Setup` — scans a QR code and saves recovery codes.
2. On login, Jellyfin's `SessionStarted` event fires; the plugin checks if the user has 2FA enabled.
3. If yes, **all API requests from that session are blocked** until 2FA is completed via `/TwoFactorAuth/Login`.
4. After verification a signed `__2fa_trust` cookie is set — that browser is trusted for 30 days; new browsers/devices still prompt.
5. Enforcement applies to every client (web, mobile, anything that creates a session), not just the browser.

---

## 🆘 Quick links

- **Locked out?** → [Troubleshooting → Recovery](Troubleshooting#-recovery--locked-out)
- **Behind a reverse proxy?** → [First-Time Setup → Reverse proxy](First-Time-Setup#behind-a-reverse-proxy) and [Troubleshooting → SWAG/fail2ban](Troubleshooting#behind-swag--fail2ban-other-services-go-offline-after-a-2fa-login)
- **Setting up Google sign-in?** → [OIDC / SSO → Google walkthrough](OIDC-SSO#setting-up-a-google-provider-walkthrough)
- **Missing controls on Android/mobile?** → [Troubleshooting → refresh the cached web shell](Troubleshooting#2fa--sso-buttons-or-the-security-sidebar-are-missing-on-android-or-mobile-web)
- **Authentik signing-key error?** → [Troubleshooting → certificate and algorithm checks](Troubleshooting#authentik-oidc-fails-with-an-expired-or-incompatible-signing-certificate)
- **Report a security issue** → [SECURITY.md](https://github.com/ZL154/JellyfinSecurity/blob/main/SECURITY.md)

---

## ❤ Support

If this plugin protects your server and you'd like to support development:

- ⭐ **[Star the repo](https://github.com/ZL154/JellyfinSecurity)** — free, helps others find it
- 💖 **[Sponsor on GitHub](https://github.com/sponsors/ZL154)**
- ☕ **[Buy me a coffee on Ko-fi](https://ko-fi.com/zl154)**

Maintained by **[@ZL154](https://github.com/ZL154)**. MIT licensed.
