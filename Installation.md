# Installation

> **Requires Jellyfin 10.11+** (10.11.9 or newer recommended), and **Jellyfin 12 is supported as of v2.6.0** via a separate .NET 10 build the catalogue installs automatically (see [Jellyfin 12](#jellyfin-12) below). The plugin depends on the auth-provider APIs introduced in 10.11. On 10.10.x or older it **will not appear in the Catalogue** — Jellyfin silently hides plugins whose `targetAbi` is newer than the server. Check your version under **Dashboard → About** and upgrade if needed.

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

## Jellyfin 12

Jellyfin 12 moved to .NET 10, and a plugin compiled against 10.11 (.NET 9) will not load there. As of **v2.6.0** the plugin ships two builds from one source, both published in the same catalogue entry:

| Jellyfin | Build | `targetAbi` |
|---|---|---|
| 10.11.x | .NET 9 | `10.11.0.0` |
| 12.x | .NET 10 | `12.0.0.0` |

The catalogue installs the build that matches your server's version automatically — there is nothing to choose, and an existing install auto-updates to the right one. Upgrading a 10.11 server to 12 later switches it to the .NET 10 build on the next update.

If you install manually from [Releases](https://github.com/ZL154/JellyfinSecurity/releases), pick the matching zip: **`…v2.6.0.0-jf12.zip`** on Jellyfin 12, and the plain **`…v2.6.0.0.zip`** on Jellyfin 10.11.

On 12 the **Two-Factor Auth** entry lives in the avatar menu (below **Profile**) rather than a side drawer, since 12's default layout has no drawer.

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
