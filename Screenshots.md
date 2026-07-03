# 📸 Screenshots

A tour of the plugin's UI. Everything below runs inside Jellyfin's own dashboard and login page — no separate app.

## Admin overview — security posture

A live security-posture score with an actionable breakdown of every hardening factor (2FA coverage, admin protection, enforcement mode, audit-chain integrity, brute-force ban, HIBP checks, and more).

<p align="center">
  <img src="https://raw.githubusercontent.com/ZL154/JellyfinSecurity/main/assets/screenshots/01-overview.png" alt="Admin security-posture dashboard" width="860">
</p>

## Signing in

The login page gains **Sign in with &lt;provider&gt;** (OIDC/SSO), **2FA**, and **passkey** buttons. When an already-signed-in session needs to confirm 2FA, the "Verify your identity" screen offers **Authenticator**, **Recovery** (recovery code), and **Email** tabs, plus an optional "trust this device" for 30 days.

| Login page — SSO / 2FA / passkey | Verify your identity (mid-session 2FA) |
| :---: | :---: |
| [![Login page with SSO, 2FA and passkey buttons](https://raw.githubusercontent.com/ZL154/JellyfinSecurity/main/assets/screenshots/02-login.png)](https://raw.githubusercontent.com/ZL154/JellyfinSecurity/main/assets/screenshots/02-login.png) | [![Verify-your-identity 2FA challenge](https://raw.githubusercontent.com/ZL154/JellyfinSecurity/main/assets/screenshots/12-verify-identity.png)](https://raw.githubusercontent.com/ZL154/JellyfinSecurity/main/assets/screenshots/12-verify-identity.png) |

There's also a full one-step login portal (username + password + code, with a recovery-code toggle):

<p align="center">
  <img src="https://raw.githubusercontent.com/ZL154/JellyfinSecurity/main/assets/screenshots/05-2fa-login-portal.png" alt="2FA login portal" width="440">
</p>

## Enrolling in 2FA

Each user self-enrolls: scan a QR code with any authenticator app (or add a passkey / email backup code).

| Setup page (TOTP + passkey + email) | Scan-the-QR enrollment |
| :---: | :---: |
| [![2FA setup page](https://raw.githubusercontent.com/ZL154/JellyfinSecurity/main/assets/screenshots/03-2fa-setup.png)](https://raw.githubusercontent.com/ZL154/JellyfinSecurity/main/assets/screenshots/03-2fa-setup.png) | [![Scan-the-QR TOTP setup](https://raw.githubusercontent.com/ZL154/JellyfinSecurity/main/assets/screenshots/04-2fa-qr.png)](https://raw.githubusercontent.com/ZL154/JellyfinSecurity/main/assets/screenshots/04-2fa-qr.png) |

## Admin tools

Per-user 2FA management, a tamper-evident login audit log, OIDC/SSO provider setup, and a full settings panel.

| Per-user 2FA management | Login audit log |
| :---: | :---: |
| [![Per-user 2FA status table](https://raw.githubusercontent.com/ZL154/JellyfinSecurity/main/assets/screenshots/06-users.png)](https://raw.githubusercontent.com/ZL154/JellyfinSecurity/main/assets/screenshots/06-users.png) | [![Login audit log](https://raw.githubusercontent.com/ZL154/JellyfinSecurity/main/assets/screenshots/08-audit.png)](https://raw.githubusercontent.com/ZL154/JellyfinSecurity/main/assets/screenshots/08-audit.png) |
| **OIDC / SSO providers** | **Settings** |
| [![OIDC / SSO provider configuration](https://raw.githubusercontent.com/ZL154/JellyfinSecurity/main/assets/screenshots/07-sso.png)](https://raw.githubusercontent.com/ZL154/JellyfinSecurity/main/assets/screenshots/07-sso.png) | [![Settings](https://raw.githubusercontent.com/ZL154/JellyfinSecurity/main/assets/screenshots/09-settings.png)](https://raw.githubusercontent.com/ZL154/JellyfinSecurity/main/assets/screenshots/09-settings.png) |

## Fully translated (8 languages)

Every screen — admin dashboard, setup, and login — is localized (English, German, Spanish, French, Italian, Japanese, Portuguese, Chinese). Example, German:

| Settings (Deutsch) | Login (Deutsch) |
| :---: | :---: |
| [![Settings in German](https://raw.githubusercontent.com/ZL154/JellyfinSecurity/main/assets/screenshots/10-settings-de.png)](https://raw.githubusercontent.com/ZL154/JellyfinSecurity/main/assets/screenshots/10-settings-de.png) | [![Login in German](https://raw.githubusercontent.com/ZL154/JellyfinSecurity/main/assets/screenshots/11-login-de.png)](https://raw.githubusercontent.com/ZL154/JellyfinSecurity/main/assets/screenshots/11-login-de.png) |

---

> New to the plugin? Start with **[Installation](Installation)** → **[First-Time Setup](First-Time-Setup)**.
