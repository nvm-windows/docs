---
title: Common Issues
sidebar_label: Common Issues
sidebar_position: 1
---

# Common Issues

FAQ for common NVM for Windows failures. Answers link to the related docs and, when known, the first GitHub report from this release cycle.

For event codes such as **NVM4305**, see [Error Codes](./error-codes).

## Install and setup

### Why does Defender or VirusTotal flag the installer or `sync.exe`?

Security tools mark new binaries. Community builds are code-signed. Download only from the official GitHub Releases page. If Defender quarantines a file, restore it. Add a process exclusion only if your policy permits it. See [Antivirus](./antivirus).

First reported: [#1384](https://github.com/nvm-windows/nvm/issues/1384). Related: [#1396](https://github.com/nvm-windows/nvm/issues/1396), [#1568](https://github.com/nvm-windows/nvm/issues/1568).

### Why can’t I choose where NVM itself installs?

Community Builds install under `%LOCALAPPDATA%\Author Software\nvm`. That program root is fixed. You set **Node.js storage** only (`InstallRoot` in setup, or `nvm config set root=...`). Silent `/DIR` stops with [NVM4100](./error-codes). See [Installers](/install/installers) and [Upgrading from v1](/guide/upgrade-from-v1).

First reported: [#1383](https://github.com/nvm-windows/nvm/issues/1383). Product note: [Discussion #1414](https://github.com/nvm-windows/nvm/discussions/1414).

### Custom Node storage put `.shim` / `proxy.exe` on the parent folder or drive root. Uninstall listed almost every process.

On older betas, DataRoot was the **parent** of a custom `InstallRoot` (example: `C:\nvm` → `C:\`). Runtime files landed on the parent. Uninstall process scans then matched the whole drive. Current builds keep runtime dirs under the program root. Use the default storage path, or a nested path such as `C:\tools\nvm\installs`. Do not use a folder directly under a drive root. See [Installers](/install/installers) ([NVM4313](./error-codes)).

First reported: [#1388](https://github.com/nvm-windows/nvm/issues/1388). Related: [#1516](https://github.com/nvm-windows/nvm/issues/1516), [#1529](https://github.com/nvm-windows/nvm/issues/1529), [#1584](https://github.com/nvm-windows/nvm/issues/1584).

### Setup is stuck on “rebuilding and prewarming module shims,” or the “Node.js processes are still running” dialog is huge.

Close terminals, IDEs, and apps that hold `node` / `npm`. Select **Check again**, or let setup close the listed NVM-owned processes. Long process lists overflowed the dialog on some displays. See [Installers](/install/installers).

First reported: [#1390](https://github.com/nvm-windows/nvm/issues/1390). Related: [#1400](https://github.com/nvm-windows/nvm/issues/1400).

### Setup shows NVM4105, NVM4106, NVM4107, or rolls back after install.

These codes mark installer timeouts or failed steps. Read the dialog text and the setup log path. For **NVM4107**, the dialog names the last registration or signing step and any installed antivirus product. The dialog does not say that product caused the hang. Submit a redacted report from that window when offered. See [Error Codes](./error-codes) (NVM41xx), [Antivirus](./antivirus), and [Installers](/install/installers).

First reported: [#1491](https://github.com/nvm-windows/nvm/issues/1491). Related: [#1566](https://github.com/nvm-windows/nvm/issues/1566), [#1572](https://github.com/nvm-windows/nvm/issues/1572), [#1582](https://github.com/nvm-windows/nvm/issues/1582).

### Setup warns it could not create the internal `.nodejs` junction.

Shim mode needs a hidden junction `{DataRoot}\.nodejs` → `.shim`. Setup can finish with this warning. Verify `.shim` exists under the program root. Do not point Node storage at a shallow path under a drive root. Reinstall, or recreate the junction after you fix the path. See [Operating Modes](/features/modes) and [Installers](/install/installers).

First reported: [#1587](https://github.com/nvm-windows/nvm/issues/1587).

### Event Log source registration failed or asked for UAC during setup.

Event source registration is optional. If you deny UAC, install continues without a dedicated event source. See [SIEM](/guide/siem) and [Installers](/install/installers).

First discussed: [Discussion #1479](https://github.com/nvm-windows/nvm/discussions/1479).

### After install, PATH still shows system Node / NVM is not first.

A Machine PATH entry for official Node can override User PATH. Run setup PATH repair again, move the NVM entries above other Node entries in Environment Variables, or remove the Machine Node entry if you do not need it. Verify with `where.exe node` and `nvm env`. See [Installers](/install/installers).

First reported: [#1425](https://github.com/nvm-windows/nvm/issues/1425). Related: [#1426](https://github.com/nvm-windows/nvm/issues/1426).

## Network and downloads

### `nvm install` fails with `context deadline exceeded` or `budget 3s`.

The catalog or mirror attempt hit its network deadline (**NVM4501**). Raise the budget for one command, or measure and save deadlines:

```powershell
nvm install 24 --relax-deadlines
nvm doctor --auto-deadlines
```

See [nvm install — Network deadlines](/command/nvm/install#network-deadlines) and [nvm doctor](/command/nvm/sync-doctor#automatic-network-deadlines).

First reported: [#1430](https://github.com/nvm-windows/nvm/issues/1430). Related: [#1588](https://github.com/nvm-windows/nvm/issues/1588).

### Mirror unreachable warnings.

Inspect the Mirrors section of `nvm env`. Set mirrors or proxy:

```powershell
nvm config set node_mirror=...
nvm config set npm_mirror=...
nvm config set proxy=...
```

See [Download Mirrors](/features/mirrors) and [nvm env](/command/nvm/env).

### Install says the version is “not found on server/mirror,” but the file opens in a browser.

Confirm architecture, the exact version string, and the mirror shown in `nvm env`. Clear stale catalog metadata with `nvm cache remove metadata`, then retry. Deadline failures look similar — see the network deadline FAQ above. See [nvm install](/command/nvm/install) and [Download Mirrors](/features/mirrors).

First reported: [#1401](https://github.com/nvm-windows/nvm/issues/1401).

### Offline / `local_install_only` still tries to fetch the version catalog.

Prefetch archives with `nvm cache add` (or a shared [`local_dir`](/cfg/registry#available-registry-keys)). Set `local_install_only=true`. Install an **exact** version (`x.y.z`). Do not use `lts` or `latest` offline. See [Local Installations](/features/local-installations) and [Air-gapped Installations](/guide/air-gapped-installations).

First reported: [#1496](https://github.com/nvm-windows/nvm/issues/1496).

## Versions, use, and config

### `vX is not installed` on `nvm use X`.

The version is missing and auto-install is off. Run `nvm list installed`. Install with `nvm install X`, or use `nvm use X --install` when your settings allow it.

### `No previously active version found.` on `nvm use last`.

No prior default exists. Run `nvm use X` once, then `nvm use last`. Check with `nvm default`.

### `No versions installed.`

No Node versions are on disk, or the storage root is wrong. Run `nvm env` and `nvm config get root`. Install with `nvm install lts`, or set the root with `nvm config set root=...`.

### `nvm install latest` installed an alpha or other prerelease.

`latest` resolves to the newest **stable** release. Governance fleets that enable tip-of-index `latest` also get prereleases. See [Version Resolution](/guide/version-resolution) and [Legacy latest policy](/guide/legacy-latest-policy).

First reported: [#1554](https://github.com/nvm-windows/nvm/issues/1554).

### Shim used a version from `package.json` `engines` instead of my default.

If the default does not satisfy `engines.node`, auto-detection selects an installed version that does. See [Version Resolution](/guide/version-resolution).

First reported: [#1495](https://github.com/nvm-windows/nvm/issues/1495).

### Alias command rejected.

The name is reserved. Run `nvm alias list`. Choose a free name such as `legacy` or `stable24`. See [Aliases](/cfg/aliases) and [nvm alias](/command/nvm/alias).

### `package.json not found` with `nvm pin --file=package.json`.

Run the command in the project root. Or pin `.nvmrc` / `.node-version`. See [nvm pin](/command/nvm/pin).

### Cache grows too large.

List and remove cache entries:

```powershell
nvm cache list
nvm cache remove version ...
nvm cache remove all
```

See [nvm cache](/command/nvm/cache).

## Shim, PATH, and package managers

### Link mode fails to activate.

The junction or symlink could not be created, or the path is invalid. Switch to shim mode with `nvm use shim`, or grant link privileges. See [Operating Modes](/features/modes) and `nvm env`.

### `CreateHardLinkFailed` — npm / npx / pnpm / yarn shims missing.

Shim entries are hard links to `proxy.exe`. Node storage (`root`) and the program root must be on the **same volume**. On a cross-drive layout, enable Developer Mode (or create-symbolic-link privilege) for the symlink fallback, or move `root` onto the program-root drive. See [Operating Modes — Shim Mode](/features/modes#shim-mode-default).

First reported: [#1570](https://github.com/nvm-windows/nvm/issues/1570). Related: [#1571](https://github.com/nvm-windows/nvm/issues/1571).

### `node` works locally but not over Windows OpenSSH (`.nodejs` is an “untrusted mount point”).

OpenSSH Redirection Guard blocks some non-admin junctions. On Certified Builds, set `RequireActivationSymlinks` and enable Developer Mode so activation uses symlinks. See [Operating Modes — Activation links and OpenSSH](/features/modes#activation-symlinks).

First reported: [#1564](https://github.com/nvm-windows/nvm/issues/1564).

### `NVM4305` — package manager blocked because the Node directory is “unsafe”.

The active version directory failed cross-user write / trust checks. Put Node storage on a private path, or repair ACLs:

```powershell
nvm doctor --autofix
```

See [Error Codes](./error-codes) (**NVM4305**) and [Understanding Security](/guide/security).

First reported: [#1389](https://github.com/nvm-windows/nvm/issues/1389). Related: [#1395](https://github.com/nvm-windows/nvm/issues/1395).

### `NVM4306` / delegated command could not be trusted.

The proxy refused an unknown or untrusted package-manager entrypoint. If you trust the module, run:

```powershell
nvm firewall trust module <name>
```

`nvm reshim` does not keep trust after the next self-update of that module. See [Error Codes](./error-codes) (**NVM4306**) and [Understanding Security](/guide/security).

First reported: [#1379](https://github.com/nvm-windows/nvm/issues/1379). Related: [#1412](https://github.com/nvm-windows/nvm/issues/1412), [#1526](https://github.com/nvm-windows/nvm/issues/1526).

### Global package installed, but the command is missing until `nvm use` or `reshim`.

Refresh shims after global installs:

```powershell
nvm reshim
```

See [Operating Modes](/features/modes) and [nvm install](/command/nvm/install).

First reported: [#1398](https://github.com/nvm-windows/nvm/issues/1398). Related: [#1422](https://github.com/nvm-windows/nvm/issues/1422).

### Yarn, pnpm, or Corepack commands are missing — or still work after uninstall.

Enable or prepare the manager for the active Node version, then run `nvm reshim`. Shim mode routes through `proxy.exe`. Tools that call `npm.cmd` by a fixed path must use [link mode](/features/modes#link-mode) or an updated launcher. See [Operating Modes](/features/modes).

First reported: [#1415](https://github.com/nvm-windows/nvm/issues/1415). Related: [#1460](https://github.com/nvm-windows/nvm/issues/1460), [#1405](https://github.com/nvm-windows/nvm/issues/1405), [Discussion #1406](https://github.com/nvm-windows/nvm/discussions/1406).

## Updates and notifications

### `nvm upgrade` fails, downloads the wrong build, or I installed with winget.

Confirm `sync.exe` with `nvm env` and `nvm doctor --list`. Run `nvm upgrade` for your installed edition. Winget packages can lag the GitHub release. See [nvm upgrade](/command/nvm/sync-upgrade) and [Installers](/install/installers).

First reported: [#1385](https://github.com/nvm-windows/nvm/issues/1385). Related: [#1450](https://github.com/nvm-windows/nvm/issues/1450), [#1531](https://github.com/nvm-windows/nvm/issues/1531), [#1544](https://github.com/nvm-windows/nvm/issues/1544).

### `sync.exe not found` for `doctor` or `upgrade`.

The sync utility is missing or corrupt. Reinstall or repair so `utils\sync.exe` is restored. Check with `nvm env` and `nvm doctor --list`.

### I keep getting beta or upgrade notifications on a stable install.

Release feeds and local settings control these prompts. Turn off upgrade prompts with `disable_upgrade` (and announcement flags) in config or machine policy. See [Notifications](/features/notifications) and [Registry Policy Reference](/cfg/registry).

First reported: [#1427](https://github.com/nvm-windows/nvm/issues/1427). Related: [#1476](https://github.com/nvm-windows/nvm/issues/1476), [#1558](https://github.com/nvm-windows/nvm/issues/1558).

## Certified Builds / policy

### `Blocked by this computer's policy.`

Machine or Governance policy blocks the change. Run `nvm config list` and `nvm config get <key>`. Ask your IT owner for the policy change. Do not override policy in the registry. See [Administrative Templates](/cfg/ad) and [Registry Policy Reference](/cfg/registry).

### Fleet notes

- Follow policy. Do not edit registry keys by hand to bypass it.
- Collect diagnostics with `nvm env --json` and `nvm doctor --json`.

## How to diagnose

1. Capture environment.

```powershell
nvm env
nvm default
nvm config list
```

2. Check install and PATH.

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

4. Apply the fix (install, use, config, cache, or mode).

5. Confirm with `nvm env` and `nvm doctor`.
