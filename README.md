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
| **Desktop app** | `desktop-v*` | Kastra Edge for macOS (`.dmg`), plus the updater artifacts (`.app.tar.gz` + `.sig`) |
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
| Edge clients (`kastra-edge`, `kastrahook`, `kastra-mcp`, `kastra-mcp-gateway`) | arm64 + amd64 | — | arm64 + amd64 (zip) |
| Desktop app | arm64 | — | — |

The Linux gap for the edge clients is **unbuilt, not decided**: they govern
desktop coding agents, and demand has led with macOS and Windows. The
control-plane `kastra` CLI ships for Linux because that's what runs on servers
and in CI. If you need the edge clients on Linux, tell us —
support@kastra.ai — it's a build matrix entry, not an architectural problem.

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

### Windows — Scoop (recommended)

> **⚠️ Do not scope shell rules with `eq` on a tool name — the name is not
> stable.** We have observed Claude Code on Windows report its shell tool as
> `PowerShell` (2.1.239) and as `Bash` (2.1.246) — the same agent, the same
> OS, seven patch releases apart, with no announcement. Whichever single name
> you pick, an `eq` rule silently never matches when it changes: nothing
> fails, nothing warns, the decision record just says ALLOW.
>
> Use `{"operator": "in", "value": "Bash,PowerShell"}`, which covers both
> observed names. Allowlist-shaped conditions (`not_in` over known-safe tools)
> are unaffected and need no change.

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

### Desktop app (macOS)

Download the `.dmg` from the newest `desktop-v*` release. The app updates
itself over the air after that; you install a `.dmg` once.

## Verifying a download

**If you installed via Homebrew or Scoop, verification already happened** —
both refuse an artifact whose SHA-256 doesn't match the pinned hash.

**For a direct download**, compare against the hash pinned in the package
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

There is currently no consolidated `SHA256SUMS` asset on the releases
themselves; the manifests above are the source of record.

### Code signing and notarization — current state, honestly

| Artifact | Status |
|---|---|
| **Desktop app (macOS)** | Signed with an Apple Developer ID, hardened runtime, **notarized and stapled**. Gatekeeper opens it normally. OTA updates are additionally signature-verified by the updater (the `.sig` next to each updater artifact). |
| **CLI binaries (macOS)** | **Not signed, not notarized.** Gatekeeper will block the first run of a downloaded binary: right-click → Open → Open once, or `xattr -d com.apple.quarantine <binary>`. Homebrew installs usually avoid the prompt. |
| **CLI binaries (Windows)** | **Not signed.** SmartScreen will warn on first run ("More info" → "Run anyway"). Code signing is planned work, not a promise with a date. |
| **CLI binaries (Linux)** | Unsigned, as is conventional; verify the SHA-256 as above. |

We list this rather than hide it: an unsigned binary asks you to trust the
download channel, so the checksum cross-check above is worth the thirty
seconds.

## Windows: known gaps

The Windows CLI port is real but younger than the macOS one. Differences you
will actually notice, tracked openly rather than discovered the hard way
(the rule-vocabulary warning above is the most important one — it's placed
with the install instructions so it's read before a fleet is pointed at an
existing policy):

- **`kastra-edge scan` warns when it cannot read a surface — take those
  warnings seriously.** Earlier builds could report "no history found" over a
  surface they never read; this release fixes that (verified on Windows
  hardware), so a clean result with no warnings is now meaningful.
- **Cursor and Codex integration is untested on Windows.** The installers
  write the config, but hook execution has not been validated there — only
  Claude Code has (end-to-end, on arm64).
- **Windows amd64 is validated on real hardware** (Windows 11 amd64,
  2026-08-26). Verified from the decision record rather than from command
  output — hooks fail open, so a silent no-op looks exactly like success:
  `login` → `install-hooks` → `doctor` → a governed Claude Code call produced
  hash-chained `user_prompt_submit` / `pre_tool` / `post_tool` decisions for an
  amd64 Windows device. arm64 was validated separately on 2026-08-22.
- **No desktop app.** Approvals (HOLDs) are resolved from the
  [console](https://app.kastra.ai) instead of a native notification — the same
  path a macOS user without the app uses. Hook governance itself does not
  depend on the app.
- **Daemon commands refuse.** `install-daemon`, `uninstall-daemon`,
  `daemon-status`, `restart-daemon`, and `sync-binaries` are macOS-only today.
  Each refuses with a reason and an alternative rather than half-working.
  These manage the desktop app's background daemon, which doesn't exist on
  Windows yet — governance does not need them.
- **Credential file protection is weaker than on macOS.** `kastra-edge login`
  stores a bearer credential at `%USERPROFILE%\.kastra\config.toml`. On macOS
  it's `0600`; on Windows it inherits your user profile's ACL — not readable
  by other unprivileged users, but a real downgrade. DPAPI/DACL hardening is
  follow-up work. The same applies to credential-bearing agent configs the
  installers write.
- **Unsigned** — see the table above.

## Support

- Product documentation and install guides: via [kastra.ai](https://kastra.ai)
- Issues with a **download or release artifact**: open an issue on this repo
- Everything else: support@kastra.ai
