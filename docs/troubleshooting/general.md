---
title: Common Issues
sidebar_label: Common Issues
sidebar_position: 1
---

# Common Issues

FAQ for frequent NVM for Windows problems. Each answer links to the matching docs and, when known, the GitHub report that first raised the topic in this release cycle.

For coded events such as **NVM4305**, see [Error Codes](./error-codes).

## Install and setup

### Why does Defender or VirusTotal flag the installer or `sync.exe`?

Security tools sometimes mark new or rarely seen binaries. Community builds are code-signed. Prefer the official GitHub release assets. If Defender quarantines a file, restore it and add a process exclusion only when your policy allows it. See [Antivirus](./antivirus).

First reported: [#1384](https://github.com/nvm-windows/nvm/issues/1384). Related: [#1396](https://github.com/nvm-windows/nvm/issues/1396), [#1568](https://github.com/nvm-windows/nvm/issues/1568).

### Why can’t I choose where NVM itself installs?

Community Builds always use the program root `%LOCALAPPDATA%\Author Software\nvm`. You can choose **Node.js storage** (`InstallRoot` / `nvm config set root=...`), not the program directory. Silent `/DIR` is rejected ([NVM4100](./error-codes)). See [Installers](../install/installers) and [Upgrading from v1](../guide/upgrade-from-v1).

First reported: [#1383](https://github.com/nvm-windows/nvm/issues/1383). Product note: [Discussion #1414](https://github.com/nvm-windows/nvm/discussions/1414).

### Custom Node storage put `.shim` / `proxy.exe` on the parent folder or drive root. Uninstall listed almost every process.

On older betas, DataRoot could become the **parent** of a custom `InstallRoot` (for example `C:\nvm` → `C:\`). That spilled runtime files onto the parent and made uninstall process scans match the whole drive. Current builds keep runtime dirs under the program root. Prefer the default storage path, or a deeper folder such as `C:\tools\nvm\installs` — not a folder directly under a drive root. See [Installers](../install/installers) ([NVM4313](./error-codes)).

First reported: [#1388](https://github.com/nvm-windows/nvm/issues/1388). Related: [#1516](https://github.com/nvm-windows/nvm/issues/1516), [#1529](https://github.com/nvm-windows/nvm/issues/1529), [#1584](https://github.com/nvm-windows/nvm/issues/1584).

### Setup is stuck on “rebuilding and prewarming module shims,” or the “Node.js processes are still running” dialog is huge.

Close terminals, IDEs, and apps that hold `node` / `npm`. Use **Check again** after you close them, or allow the installer to close listed NVM-owned processes. A dialog that cannot fit on screen was reported for long process lists. See [Installers](../install/installers).

First reported: [#1390](https://github.com/nvm-windows/nvm/issues/1390). Related: [#1400](https://github.com/nvm-windows/nvm/issues/1400).

### Setup shows NVM4105, NVM4106, NVM4107, or rolls back after install.

Those codes are installer hang nets or step failures. Read the message and the setup log path on the failure dialog. You can submit a redacted report from that window. See [Error Codes](./error-codes) (NVM41xx) and [Installers](../install/installers).

First reported: [#1491](https://github.com/nvm-windows/nvm/issues/1491). Related: [#1566](https://github.com/nvm-windows/nvm/issues/1566), [#1572](https://github.com/nvm-windows/nvm/issues/1572), [#1582](https://github.com/nvm-windows/nvm/issues/1582).

### Setup warns it could not create the internal `.nodejs` junction.

Shim mode needs a hidden junction `{DataRoot}\.nodejs` → `.shim`. The warning can appear even when setup finishes. Confirm `.shim` exists under the program root, avoid shallow custom storage parents, then repair with a reinstall or by recreating the junction after you fix the path. See [Operating Modes](../features/modes) and [Installers](../install/installers).

First reported: [#1587](https://github.com/nvm-windows/nvm/issues/1587).

### Event Log source registration failed or asked for UAC during setup.

Registration is best-effort. If UAC is denied on a locked-down PC, install can continue without a dedicated event source. See [SIEM](../guide/siem) and [Installers](../install/installers).

First discussed: [Discussion #1479](https://github.com/nvm-windows/nvm/discussions/1479).

### After install, PATH still prefers system Node / NVM is not first.

User PATH can lose to a Machine PATH entry for official Node. Re-run setup PATH repair, move NVM ahead in Environment Variables, or remove the conflicting Machine Node entry if you no longer need it. Check with `where.exe node` and `nvm env`. See [Installers](../install/installers).

First reported: [#1425](https://github.com/nvm-windows/nvm/issues/1425). Related: [#1426](https://github.com/nvm-windows/nvm/issues/1426).

## Network and downloads

### `nvm install` fails with `context deadline exceeded` or `budget 3s`.

The catalog or mirror attempt used up its network deadline (**NVM4501**). Retry with a higher budget for one command, or measure and save lasting deadlines.

```powershell
nvm install 24 --relax-deadlines
nvm doctor --auto-deadlines
```

See [nvm install — Network deadlines](../command/nvm/install/#network-deadlines) and [nvm doctor](../command/nvm/sync-doctor#automatic-network-deadlines).

First reported: [#1430](https://github.com/nvm-windows/nvm/issues/1430). Related: [#1588](https://github.com/nvm-windows/nvm/issues/1588).

### Mirror unreachable warnings.

Check proxy and mirror settings. Use `nvm env` (Mirrors section), then set mirrors or proxy as needed:

```powershell
nvm config set node_mirror=...
nvm config set npm_mirror=...
nvm config set proxy=...
```

See [Download Mirrors](../features/mirrors) and [nvm env](../command/nvm/env).

### Install says the version is “not found on server/mirror,” but the file opens in a browser.

Confirm arch, exact version string, and which mirror `nvm env` uses. Clear stale catalog metadata if needed (`nvm cache remove metadata`), then retry. Deadline failures can look similar — see the network deadline FAQ above. See [nvm install](../command/nvm/install/) and [Download Mirrors](../features/mirrors).

First reported: [#1401](https://github.com/nvm-windows/nvm/issues/1401).

### Offline / `local_install_only` still tries to fetch the version catalog.

Prefetch archives with `nvm cache add` (or a shared [`local_dir`](../cfg/registry#available-registry-keys)), set `local_install_only=true`, and install an **exact** version (`x.y.z`), not `lts` / `latest`. See [Local Installations](../features/local-installations) and [Air-gapped Installations](../guide/air-gapped-installations).

First reported: [#1496](https://github.com/nvm-windows/nvm/issues/1496).

## Versions, use, and config

### `vX is not installed` on `nvm use X`.

The version is missing and auto-install is off. Run `nvm list installed`, then `nvm install X` (or `nvm use X --install` when allowed).

### `No previously active version found.` on `nvm use last`.

No prior default is stored yet. Activate one version with `nvm use X`, then retry `nvm use last`. Check with `nvm default`.

### `No versions installed.`

Fresh install or wrong storage root. Run `nvm env` and `nvm config get root`, then `nvm install lts` or fix the root with `nvm config set root=...`.

### `nvm install latest` installed an alpha or other prerelease.

By default, `latest` means newest **stable**. Governance fleets can enable tip-of-index `latest` (including prereleases). See [Version Resolution](../guide/version-resolution) and [Legacy latest policy](../guide/legacy-latest-policy).

First reported: [#1554](https://github.com/nvm-windows/nvm/issues/1554).

### Shim used a version from `package.json` `engines` instead of my default.

When the default does not satisfy `engines.node`, auto-detection can switch to an installed version that does. See [Version Resolution](../guide/version-resolution).

First reported: [#1495](https://github.com/nvm-windows/nvm/issues/1495).

### Alias command rejected.

That name is reserved. List aliases with `nvm alias list` and pick a non-reserved name (for example `legacy`, `stable24`). See [Aliases](../cfg/aliases) and [nvm alias](../command/nvm/alias/).

### `package.json not found` with `nvm pin --file=package.json`.

Run the command in the project root, or pin `.nvmrc` / `.node-version` instead. See [nvm pin](../command/nvm/pin).

### Cache grows too large.

List and trim the cache:

```powershell
nvm cache list
nvm cache remove version ...
nvm cache remove all
```

See [nvm cache](../command/nvm/cache/).

## Shim, PATH, and package managers

### Link mode fails to activate.

Junction or symlink privilege is missing, or the path is invalid. Try shim mode (`nvm use shim`) or grant link privileges. See [Operating Modes](../features/modes) and `nvm env`.

### `CreateHardLinkFailed` — npm / npx / pnpm / yarn shims missing.

Shim entries are hard links to `proxy.exe` and need the **same volume** as Node storage. Cross-drive layouts need a symlink fallback (Developer Mode or create-symbolic-link privilege), or keep `root` on the same drive as the program root. See [Operating Modes — Shim Mode](../features/modes#shim-mode-default).

First reported: [#1570](https://github.com/nvm-windows/nvm/issues/1570). Related: [#1571](https://github.com/nvm-windows/nvm/issues/1571).

### `node` works locally but not over Windows OpenSSH (`.nodejs` is an “untrusted mount point”).

OpenSSH Redirection Guard can block non-admin junctions. Certified Builds can require activation **symlinks** (`RequireActivationSymlinks`) with Developer Mode. See [Operating Modes — Activation links and OpenSSH](../features/modes#activation-symlinks).

First reported: [#1564](https://github.com/nvm-windows/nvm/issues/1564).

### `NVM4305` — package manager blocked because the Node directory is “unsafe”.

The active version directory failed cross-user write / trust checks. Prefer a private install root, or repair ACLs:

```powershell
nvm doctor --autofix
```

See [Error Codes](./error-codes) (**NVM4305**) and [Understanding Security](../guide/security).

First reported: [#1389](https://github.com/nvm-windows/nvm/issues/1389). Related: [#1395](https://github.com/nvm-windows/nvm/issues/1395).

### `NVM4306` / delegated command could not be trusted.

The proxy refused an unknown or untrusted package-manager entrypoint. If you trust the module:

```powershell
nvm firewall trust module <name>
```

`nvm reshim` alone may not keep trust after the next self-update. See [Error Codes](./error-codes) (**NVM4306**) and [Understanding Security](../guide/security).

First reported: [#1379](https://github.com/nvm-windows/nvm/issues/1379). Related: [#1412](https://github.com/nvm-windows/nvm/issues/1412), [#1526](https://github.com/nvm-windows/nvm/issues/1526).

### Global package installed, but the command is missing until `nvm use` or `reshim`.

Refresh shims after global installs:

```powershell
nvm reshim
```

See [Operating Modes](../features/modes) and [nvm install](../command/nvm/install/).

First reported: [#1398](https://github.com/nvm-windows/nvm/issues/1398). Related: [#1422](https://github.com/nvm-windows/nvm/issues/1422).

### Yarn, pnpm, or Corepack commands are missing — or still work after uninstall.

Enable or prepare the manager for the active Node version, then `nvm reshim`. Shim mode routes through `proxy.exe`; tools that launch `npm.cmd` by fixed path may need [link mode](../features/modes#link-mode) or an updated launcher. See [Operating Modes](../features/modes).

First reported: [#1415](https://github.com/nvm-windows/nvm/issues/1415). Related: [#1460](https://github.com/nvm-windows/nvm/issues/1460), [#1405](https://github.com/nvm-windows/nvm/issues/1405), [Discussion #1406](https://github.com/nvm-windows/nvm/discussions/1406).

## Updates and notifications

### `nvm upgrade` fails, downloads the wrong build, or I installed with winget.

Confirm `sync.exe` is present (`nvm env`, `nvm doctor --list`). Prefer the in-app / `nvm upgrade` path that matches your edition. Winget packaging can lag GitHub releases. See [nvm upgrade](../command/nvm/sync-upgrade) and [Installers](../install/installers).

First reported: [#1385](https://github.com/nvm-windows/nvm/issues/1385). Related: [#1450](https://github.com/nvm-windows/nvm/issues/1450), [#1531](https://github.com/nvm-windows/nvm/issues/1531), [#1544](https://github.com/nvm-windows/nvm/issues/1544).

### `sync.exe not found` for `doctor` or `upgrade`.

The sync utility is missing or corrupt. Reinstall or repair the distribution so `utils\sync.exe` is restored. Check with `nvm env` and `nvm doctor --list`.

### I keep getting beta or upgrade notifications on a stable install.

Announcement and upgrade prompts follow release feeds and local settings. Disable unwanted channels with config / policy when available (`disable_upgrade`, announcement flags). See [Notifications](../features/notifications) and [Registry Policy Reference](../cfg/registry).

First reported: [#1427](https://github.com/nvm-windows/nvm/issues/1427). Related: [#1476](https://github.com/nvm-windows/nvm/issues/1476), [#1558](https://github.com/nvm-windows/nvm/issues/1558).

## Certified Builds / policy

### `Blocked by this computer's policy.`

A Governance or machine policy setting is enforced. List settings with `nvm config list` / `nvm config get <key>`, then work with your IT owner. Do not force local overrides. See [Administrative Templates](../cfg/ad) and [Registry Policy Reference](../cfg/registry).

### Fleet notes

- Prefer policy-compliant remediation over manual registry edits.
- Collect machine-readable diagnostics with `nvm env --json` and `nvm doctor --json`.

## How to diagnose

1. Capture environment.

```powershell
nvm env
nvm default
nvm config list
```

2. Validate install and PATH.

```powershell
nvm list installed
nvm list cached
where.exe node
```

3. Run diagnostics.

```powershell
nvm doctor --list
nvm doctor
```

4. Apply a targeted fix (install, use, config, cache, or mode).

5. Re-verify with `nvm env` and `nvm doctor`.
