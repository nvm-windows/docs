---
title: env
sidebar_position: 8
---

# nvm env

Display environment details used by NVM for Windows.

## Usage

```powershell
Usage: nvm env [flags]
```

## Arguments

This command takes no arguments.

## Flags

| Flag | Short | Description |
|------|-------|-------------|
| `--json` | | Full diagnostic report as JSON. |
| `--relax-deadlines` | | Raise network deadlines for this command (for example when measuring slow mirrors). Omit a value to triple the configured budgets, or pass milliseconds. |
| `--timeout-catalog-ms` | | Set the catalog fetch deadline for this command, in milliseconds. |
| `--timeout-catalog-mirror-ms` | | Set the per-mirror catalog deadline for this command, in milliseconds. |
| `--timeout-reachability-ms` | | Set the reachability check deadline for this command, in milliseconds. |
| `--timeout-download-ms` | | Set the download deadline for this command, in milliseconds. |

## Report sections

| Section | Contents |
|---------|----------|
| Computer | Windows version/build, shell, admin, developer mode, and antivirus |
| Installation | NVM version, install path, upgrade policy |
| Version management | Mode, active version, install/cache roots, sizes and counts |
| Mirrors | Node and npm mirror URLs and reachability |
| License | Optional commercial license summary when present _(Certified Builds)_ |

## Examples

```powershell
# human-readable diagnostics
nvm env

# machine-readable report for tooling/support
nvm env --json

# save to file for ticket attachment
nvm env --json > nvm-env.json
```

## Sample output

```powershell
NVM For Windows
├─ Version            : v2.0.0-alpha.1
├─ Status             : on
├─ Operating Mode     : shim
└─ Installed Versions : 4
```

## Verified transcript (local run)

```powershell
PS> nvm env --help
Usage: nvm env [flags]

Flags:
  --json    Output in JSON format.
```

Use this command when troubleshooting path, root, and runtime behavior.
