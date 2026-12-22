---
title: Antivirus
sidebar_label: Antivirus
sidebar_position: 3
---

# Antivirus

Security software can lock the Windows key store while `npm upgrade -g` runs. The first `nvm reshim` then fails. The second `nvm reshim` often succeeds because the lock is gone.

## What you see

The command prints **NVM4312**. The message names key `AuthorSoftware.NVM.VerifyCache`. It also names the key provider and a status such as `0x80090016`.

When `pubkey.cer` is present, the key was not deleted. NVM for Windows keeps only the public key in its `.verify` folder. The private key stays in the user CNG store under `%APPDATA%\Microsoft\Crypto\Keys`.

`nvm env` lists the antivirus product under **My Computer**. The label is `Not Detected` when Windows Security Center has no antivirus data. NVM4312 uses the same label. The message says the product is installed. It does not say that product blocked the call.

`nvm doctor` reports a missing verify key in the Verify cache check. The note names installed antivirus software and says that software may lock the key store. The note includes event code NVM4312.

NVM for Windows opens the key four times before it reports NVM4312. Certified Builds also write event `verify_key.open_failed` (Event ID 122) to `NVM for Windows/Operational`.

## Resolve the failure

1. Run `nvm reshim` again.
2. If NVM4312 remains, allow these processes to use the Microsoft Software Key Storage Provider and key container `AuthorSoftware.NVM.VerifyCache`:
   - `C:\Program Files\Author Software\nvm\nvm.exe`
   - `C:\Program Files\Author Software\nvm\utils\reshim.exe`

   On a per-user install, use the same file names under `%LOCALAPPDATA%\Author Software\nvm`.

3. For Microsoft Defender, add those two paths as **process** exclusions. Put the exclusions in a Defender Group Policy or an Intune antivirus profile. Do not put them in the NVM ADMX policy. Do not exclude `%APPDATA%\Microsoft\Crypto\Keys`. Tamper Protection blocks `Add-MpPreference` on the PC, so use the policy.
4. Arctic Wolf, CrowdStrike, and SentinelOne ignore Defender exclusions. Set the process exception in that product's console.

A publisher allow for Author Software Inc. can allow the programs to start. It does not turn off a hook on `ncrypt.dll`.

## Setup hang NVM4107

Setup registers and signs installed Node.js versions with `nvm.exe`. That step has a hang limit. Community setup allows 10 minutes, plus 2 minutes for each version, and stops at 30 minutes. Certified setup allows 30 minutes.

If the step reaches the hang limit, setup stops `nvm.exe` and rolls back. The failure window shows **NVM4107**. The message names the last setup step, how long the process stayed flat, and any other process that held `nvm.exe` or `node.exe`.

When Windows Security Center or a known agent reports a product, the message names that product as installed. The message does not say that the product caused the hang. When setup cannot read the product list, the message omits the product name.

Security software can hold `nvm.exe` or `node.exe`. If your policy allows it, exclude the NVM data folders from realtime scanning. Do not disable enterprise antivirus or EDR agents.

An interactive setup also warns before a large Node.js migration. Setup shows that warning when the tree has at least 100,000 files or 1 GiB, or when the detected product is not Microsoft Defender. A silent setup writes the same facts to the log and does not show the warning.
