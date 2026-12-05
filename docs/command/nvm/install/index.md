---
title: install
sidebar_position: 1
---

# nvm install

Install one or more versions of Node.js.

**Aliases:** `i`, `add`

## Usage

```powershell
nvm install [<version> ...] [flags]
```

Default subcommand when you pass version arguments directly (for example `nvm install 24`). With no version, installs `latest` (newest stable release) — same as `nvm install latest`.

## Subcommands

| Subcommand | Description |
|------------|-------------|
| *(default)* | Install one or more versions — this page. |
| [`native-tools`](./native-tools) | Run `install_tools.bat` from the newest eligible install. |

## Arguments

| Argument | Required | Description |
|----------|----------|-------------|
| `<version> ...` | No | One or more [version specifiers](../../../guide/version-resolution). Omit to install `latest` (stable). |

## Flags

| Flag | Short | Description |
|------|-------|-------------|
| `--copy-from` | | Copy global modules from an existing installed version at install time. |
| `--from` | | Install global modules using the module list from another installed version. |
| `--cache` | | Save downloaded artifacts into the cache for reuse. |
| `--no-cache` | | Install without caching (unless local-only policy/source applies). |
| `--force` | | Reinstall even if the target version already exists. |
| `--insecure` | | Accept invalid TLS/SSL certificates from download sources. Use only in controlled networks. |
| `--relax-deadlines` | | Raise network deadlines for this command. Omit a value to triple the configured budgets. Pass a positive millisecond value to set catalog, mirror, and reachability to that budget (download rises to the same value when it is lower). |
| `--timeout-catalog-ms` | | Set the catalog fetch deadline for this command, in milliseconds. |
| `--timeout-catalog-mirror-ms` | | Set the per-mirror catalog deadline for this command, in milliseconds. |
| `--timeout-reachability-ms` | | Set the reachability check deadline for this command, in milliseconds. |
| `--timeout-download-ms` | | Set the download deadline for this command, in milliseconds. |

Internal flags (`--notify`, `--debug`) exist for automation and are hidden from normal help output.

## Examples

```powershell
nvm install
nvm install latest
nvm install lts
nvm install alpha
nvm install 24
nvm install 22.14.0 20.19.1
nvm install lts/iron
nvm install lts/-1
nvm install 24 --cache
nvm install 24 --no-cache
nvm install 24.0.0 --force
nvm install 24 --copy-from=22.14.0
nvm install 24 --from=22.14.0
nvm install 24 --relax-deadlines
nvm install 24 --relax-deadlines 15000
nvm install 24 --timeout-catalog-ms 10000
```

## Sample output

```powershell
Installing Node.js v24.1.0...
Downloading node-v24.1.0-win-x64.7z...
Extracting files...
Installed Node.js v24.1.0
```

## Behavior notes

- If [`local_dir`](../../../cfg/registry#available-registry-keys) is configured, installs use that location as the source/cache root.
- If [`local_install_only`](../../../cfg/registry#available-registry-keys) is enabled, installs are restricted to local sources.
- Auto-install module list ([`auto_installed_modules`](../../../cfg/core#downloads-and-mirrors)) is applied during install.

## Network deadlines \{#network-deadlines\}

Catalog lookup, mirror attempts, reachability checks, and downloads each have a millisecond budget. The default catalog budget is **3000 ms**. A slow or distant mirror fails with `context deadline exceeded` or `budget 3s` (**NVM4501**) even when the mirror URL is valid.

For one command:

1. Retry with `--relax-deadlines` (triples every budget for that run).
2. Or pass an explicit budget, for example `--relax-deadlines 15000` or `--timeout-catalog-ms 10000`.
3. For a lasting change, run [`nvm doctor --auto-deadlines`](/command/nvm/sync-doctor#automatic-network-deadlines).

Per-step `--timeout-*-ms` flags replace only that step and win over `--relax-deadlines` for the same step.

See also [Local Installations](../../../features/local-installations), [Air-gapped Installations](../../../guide/air-gapped-installations), [nvm cache](../cache/), [nvm use](../use/), and [Error Codes](../../../troubleshooting/error-codes) (**NVM4501**).
