# Linux notes (my cheat sheet)

How to use this file: every time you learn a command, add a row to today's table.
Keep it to one line each. Re-read it before each warm-up.

## Day 0 - Sun 20 Dec: first login to linux01 (Azure, Sweden Central)

| Command | What it does | Example |
| --- | --- | --- |
| `ssh -i key.pem user@IP` | Log in to a remote Linux server with a key | `ssh -i $HOME\.ssh\linux01_key.pem azureuser@<IP>` |
| `sudo` | Run the next command as admin | `sudo apt update` |
| `apt update` | Refresh the list of available updates (installs nothing) | `sudo apt update` |
| `apt upgrade -y` | Install updates, auto-answer yes | `sudo apt upgrade -y` |
| `&&` | Run the next command only if the first worked | `cmd1 && cmd2` |
| `hostnamectl` | Show server name, OS version and kernel | `hostnamectl` |
| `df -h` | Disk free space, human-readable | `df -h` |
| `free -h` | RAM used and free, human-readable | `free -h` |
| `exit` | Log out of the server | `exit` |

Tricks: Tab = autocomplete, Up arrow = last command, `man <cmd>` = manual (q to quit), `<cmd> --help` = short help.

## Day 1 - Mon 21 Dec: moving around folders

| Command | What it does | Example |
| --- | --- | --- |
|  |  |  |

## What I found on linux01

- Ubuntu 24.04.5 LTS, kernel 7.0.0-1020-azure, x86-64, running on Hyper-V (Azure)
- 29G root disk, 8% used. 886Mi RAM, no swap
- 34 security updates installed on first boot

## Problems I hit and how I fixed them

| Problem | Fix |
| --- | --- |
| SSH said "Permission denied (publickey)" | Key wasn't in .ssh. Moved the .pem from Downloads to `$HOME\.ssh` and fixed its permissions with icacls |
| Typed `sudo apt update && sudo apt` (forgot `upgrade -y`) and got the apt help page | A command with no action prints its usage. Re-ran with `upgrade -y` |
| Azure wouldn't create the VM in UK or West Europe | Free account restrictions. Used Sweden Central and size B2ts_v2 |
