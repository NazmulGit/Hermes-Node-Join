# Hermes Node Join

One command that lets the **Hermes hub manager** reach another machine over SSH, so it can check it, install Hermes
on it and give it work. Works on **macOS, Linux and Windows**, over **Tailscale** or the **same LAN**.

**Password protected:** the joiner inside these scripts is encrypted. The command asks for the **join password**;
without it nothing runs and nothing changes. Ask the hub owner for the password.

## Run it on the machine you want to add

**macOS / Linux** (Terminal):
```bash
curl -fsSL https://raw.githubusercontent.com/NazmulGit/Hermes-Node-Join/main/join.sh | bash
```

**Windows** (PowerShell; it asks for Administrator itself):
```powershell
irm https://raw.githubusercontent.com/NazmulGit/Hermes-Node-Join/main/join.ps1 -OutFile $env:TEMP\hnj.ps1; powershell -ExecutionPolicy Bypass -File $env:TEMP\hnj.ps1
```

You'll see `Join password:` (typing is hidden). Three wrong tries and it stops.

Options: `--check` / `-Check` (status only), `--uninstall` / `-Uninstall` (remove access), `--yes` / `-Yes`
(no questions), `--no-notify` / `-NoNotify`. Example: `curl -fsSL .../join.sh | bash -s -- --check`.
Automation: set `HNJ_PASSWORD` in the environment to skip the prompt.

## What it does after the password is accepted

| Step | macOS | Linux | Windows |
|---|---|---|---|
| 1. SSH server | turns on Remote Login (or opens the setting for you) | installs + starts `openssh-server` | installs + starts OpenSSH Server, firewall rule for LAN + Tailscale only |
| 2. Hub key | adds ONE public key to `~/.ssh/authorized_keys` | same | same, plus `administrators_authorized_keys` with locked ACLs |
| 3. Tailscale | checks it | checks it, offers the official install | checks it |
| 4. Node file | `~/.hermes-node/node.json`: hostname, user, OS, CPU, RAM, disk, IPs | same | same |
| 5. Tell the hub | sends `node.json` to the hub over Tailscale | same | same |
| 6. Worker tuning | jobs folder; no system sleep on charger (`pmset -c sleep 0`) | jobs folder; suspend/hibernate masked | jobs folder; Defender excludes Hermes folders + its python (real-time stays ON), scans low-priority max 20% CPU idle-only; long paths on; no sleep/hibernate on AC |

## Security

- **Encrypted payload:** AES-256-CBC, key from PBKDF2-SHA256 with 300,000 rounds and a fresh salt every build
  (OpenSSL `enc` format). macOS/Linux decrypt with `openssl`/LibreSSL; Windows with built-in .NET. The decrypted
  script lives in a private temp file only while it runs.
- **Public key only:** the hub's private key never leaves the hub. No secret is stored in this repo.
- **Password change:** the owner rebuilds the scripts with a new password; the old password stops working for every
  new download at once.
- Admin/sudo prompts are typed by you, on that machine. Access is as your user, only from the hub that holds the key.
- **Undo any time:** run the same command with `--uninstall` / `-Uninstall`.

## License
MIT
