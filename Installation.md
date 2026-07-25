# Installation

> **Requires Jellyfin 10.11+** (10.11.9 or newer recommended). The plugin depends on the auth-provider APIs introduced in 10.11. On 10.10.x or older it **will not appear in the Catalogue** — Jellyfin silently hides plugins whose `targetAbi` is newer than the server. Check your version under **Dashboard → About** and upgrade if needed.

---

## Install from the catalogue (recommended)

1. Open Jellyfin → **Dashboard → Plugins → Repositories**.
2. Click **+** and add this URL:
   ```
   https://raw.githubusercontent.com/ZL154/JellyfinSecurity/main/manifest.json
   ```
3. Save and refresh plugins.
4. Go to the **Catalogue** tab → install **Jellyfin Security**.
5. Restart Jellyfin.

Upgrades are in-place — every persisted record (TOTP, passkeys, OIDC links, trusted browsers, paired devices, audit history) carries over.

---

## Build from source

```powershell
# Windows
.\build.ps1 -Install
```

```bash
# Linux/macOS
chmod +x build.sh && ./build.sh --install
```

`build.sh` is a fat-package builder: managed assemblies are published once without a RID, then per-RID native libs (`linux-x64`, `linux-arm64`, `linux-musl-x64`) are bundled into `runtimes/<rid>/native/` with a copy at the plugin root. This is what makes recovery-code PDF generation work on Raspberry Pi, Apple-Silicon Linux, and Alpine.

---

## Manual install

Download the release ZIP and extract the complete `TwoFactorAuth/` directory into the plugin directory. Keep every bundled DLL, `meta.json`, `logo.png`, and the `runtimes/` directory together. Do not cherry-pick only the main plugin DLL: OIDC, passkeys, GeoIP, recovery-code PDFs, and multi-architecture native support require the packaged dependencies.

Release builds validate the plugin version, Jellyfin metadata, required assemblies, case-sensitive file names, and artwork before the ZIP is produced.

**Plugin directory by OS:**

| Platform | Path |
|---|---|
| Docker | `/config/plugins/TwoFactorAuth/` |
| Linux | `~/.local/share/jellyfin/plugins/TwoFactorAuth/` |
| Windows | `%LOCALAPPDATA%\jellyfin\plugins\TwoFactorAuth\` |

Restart Jellyfin after copying.

---

## Verifying the download

Every release ships `.md5` and `.sha256` files alongside the `.zip` so you can confirm the artifact wasn't tampered with after upload. Releases are also Sigstore-signed with SLSA build-provenance attestation. See [Releases](https://github.com/ZL154/JellyfinSecurity/releases).

---

## Next steps

- [First-Time Setup](First-Time-Setup) — enable the plugin and enroll your first user.
- [OIDC / SSO](OIDC-SSO) — add Google/Authentik/Keycloak/etc. sign-in.
