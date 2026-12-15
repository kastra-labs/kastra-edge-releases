# Kastra Edge — releases

This repository is the **public release feed for Kastra Edge**: binaries only,
no source. The source lives in a private repository; CI builds there and
publishes here so package managers and the in-app updater can fetch assets
without credentials.

If you're evaluating Kastra, start at [kastra.ai](https://kastra.ai). This repo
is the download endpoint, not the product documentation.

## What's published here

Two release channels, plus one rolling pointer:

| Channel | Tag pattern | Contents |
|---|---|---|
| **CLI** | `cli-v*` | `kastra` (control-plane CLI) and the edge clients: `kastrahook`, `kastra-edge`, `kastra-mcp`, `kastra-mcp-gateway` |
| **Desktop app** | `desktop-v*` | macOS (`.dmg`) and Windows (`-setup.exe`) installers, updater artifacts and signatures |
| **Updater feed** | `desktop-latest` | Rolling release holding `latest.json`, which installed desktop apps poll for over-the-air updates |

> **Why every CLI release is marked "Pre-release":** it's deliberate and does
> not indicate stability. A non-prerelease would become this repo's
> `/releases/latest/`, which older desktop installs use as their update feed —
> a CLI release there (which carries no `latest.json`) would break their update
> check. Judge a CLI release by its version, not by the pre-release badge.

### Platforms

| Artifact | macOS | Linux | Windows |
|---|---|---|---|
| `kastra` (control-plane CLI) | arm64 + amd64 | arm64 + amd64 | arm64 + amd64 (zip) |
| Edge clients (`kastra-edge`, `kastrahook`, `kastra-mcp`, `kastra-mcp-gateway`) | arm64 + amd64 | arm64 + amd64 (tar.gz) | arm64 + amd64 (zip) |
| Desktop app | arm64 | — | x64 installer (emulated on ARM64) |

Check the assets on the exact tag you intend to install. Older releases may cover fewer platforms. See [platform support](https://docs.kastra.ai/start/platform-support) for agent compatibility.

## Install

### macOS — Homebrew (recommended)

```bash
brew install kastra-labs/tap/kastra-edge   # edge clients (hooks, MCP, scanner)
brew install kastra-labs/tap/kastra        # control-plane CLI only
```

Upgrade with `brew upgrade`. The formulae live in
[`kastra-labs/homebrew-tap`](https://github.com/kastra-labs/homebrew-tap) and
pin the SHA-256 of every artifact, so Homebrew verifies each download
automatically.

### Linux — Edge archive

Choose `kastra-edge-bundle-linux-amd64.tar.gz` (x86_64) or `kastra-edge-bundle-linux-arm64.tar.gz` (aarch64) from a `cli-v*` release, for example [0.14.2](../../releases/tag/cli-v0.14.2). Check the archive with `sha256sum` before extraction. Compare with a trusted digest for that exact release. The adjacent `.sha256` detects corruption but does not independently authenticate the archive.

Extract into a new private directory and install the four Edge executables in a user-owned directory on `PATH`. Hooks do not need a desktop app or packaged daemon. The `kastra` operator CLI is a separate download.

### Windows — Scoop (recommended)

Current hooks normalize the Windows shell tool name to `Bash`. Older hooks may report `PowerShell`. Check the tool name in Activity when upgrading a mixed fleet.

```powershell
scoop install git    # scoop requires git for third-party buckets
scoop bucket add kastra https://github.com/kastra-labs/scoop-bucket
scoop install kastra-edge   # edge clients
scoop install kastra        # control-plane CLI only
```

Upgrade with `scoop update kastra-edge`. The manifests live in
[`kastra-labs/scoop-bucket`](https://github.com/kastra-labs/scoop-bucket) and
pin the SHA-256 of every zip, so Scoop verifies each download automatically.

### Direct download

Grab assets from the [releases page](../../releases). Binaries are
statically-linked Go executables — extract, place on your `PATH`, run. There is
no self-update on this path; re-download to upgrade.

### Desktop app (macOS and Windows)

Choose the Apple silicon `.dmg` or Windows x64 `-setup.exe` from a `desktop-v*` release, for example [0.1.74](../../releases/tag/desktop-v0.1.74). Use the installer for first setup. The app checks for signed updates thereafter.

## Verifying a download

**If you installed via Homebrew or Scoop, verification already happened** —
both refuse an artifact whose SHA-256 doesn't match the pinned hash.

**For a direct macOS or Windows CLI download**, compare against the hash pinned in the package
manifests, which are the public record of what CI built:

```bash
shasum -a 256 kastra-edge-bundle-darwin-arm64.tar.gz
# compare against the sha256 for this version in:
#   https://github.com/kastra-labs/homebrew-tap/blob/main/Formula/kastra-edge.rb
```

```powershell
Get-FileHash kastra-edge-bundle-windows-amd64.zip -Algorithm SHA256
# compare against the hash for this version in:
#   https://github.com/kastra-labs/scoop-bucket/blob/main/bucket/kastra-edge.json
```

The manifests are rendered by the same CI run that computes the hashes, and the
release fails if any hash is missing or malformed — a manifest is never
published with an empty or partial hash.

For Linux Edge archives, follow the [Linux verification steps](#linux--edge-archive) above.

### Code signing and notarization — current state, honestly

| Artifact | Status |
|---|---|
| **Desktop app (macOS)** | Signed with an Apple Developer ID, hardened runtime, **notarized and stapled**. Gatekeeper opens it normally. OTA updates are additionally signature-verified by the updater (the `.sig` next to each updater artifact). |
| **CLI binaries (macOS)** | **Not signed, not notarized.** Gatekeeper will block the first run of a downloaded binary: right-click → Open → Open once, or `xattr -d com.apple.quarantine <binary>`. Homebrew installs usually avoid the prompt. |
| **Desktop app (Windows)** | The x64 installer and bundled CLIs are signed by Kastra Labs Inc. |
| **Standalone CLI archives (Windows)** | Unsigned. Verify the archive against the Scoop manifest for the same release. |
| **CLI binaries (Linux)** | Unsigned, as is conventional; verify the SHA-256 as above. |

We list this rather than hide it: an unsigned binary asks you to trust the
download channel, so the checksum cross-check above is worth the thirty
seconds.

## Windows: known gaps

For Windows installations, check the following before rollout:

- **`kastra-edge scan` warns when it cannot read a surface — take those
  warnings seriously.** Earlier builds could report "no history found" over a
  surface they never read; this release fixes that (verified on Windows
  hardware), so a clean result with no warnings is now meaningful.
- **Cursor and Codex:** confirm hook compatibility for your host version with Kastra. Managed model sessions are disabled on Windows.
- **Windows amd64 is validated on real hardware** (Windows 11 amd64,
  2026-08-26). Verified from the decision record rather than from command
  output — hooks fail open, so a silent no-op looks exactly like success:
  `login` → `install-hooks` → `doctor` → a governed Claude Code call produced
  hash-chained `user_prompt_submit` / `pre_tool` / `post_tool` decisions for an
  amd64 Windows device. arm64 was validated separately on 2026-08-22.
- **Hooks work without the desktop app.** Review HOLDs in the [console](https://app.kastra.ai). Check `kastra-edge help` for the commands available on your platform.
- **Daemon commands** use a per-user Windows Scheduled Task. `sync-binaries` remains macOS-only.
- **Credential files:** current Edge builds set an owner-only access list on Windows, including `%USERPROFILE%\.kastra\config.toml`.

## Support

- Product documentation and install guides: via [kastra.ai](https://kastra.ai)
- Issues with a **download or release artifact**: open an issue on this repo
- Everything else: support@kastra.ai
