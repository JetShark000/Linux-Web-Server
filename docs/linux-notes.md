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
| `pwd` | Show which folder I'm in | `pwd` |
| `cd` | Change folder (`~` is my home folder) | `cd practise/day1` |
| `mkdir -p` | Make a folder, and any parent folders it needs | `mkdir -p practise/day1` |
| `ls -la` | List everything, with permissions and hidden files | `ls -la` |
| `echo "text" > file` | Write text to a file, replacing what's there | `echo "Lab 1 started" > log.txt` |
| `echo "text" >> file` | Add text to the end of a file | `echo "Second line" >> log.txt` |
| `cat` | Show what's in a file | `cat log.txt` |

## Fri 25 Dec: joining linux01 to Active Directory

| Command | What it does | Example |
| --- | --- | --- |
| `resolvectl query` | Check DNS can find a name | `resolvectl query corp.omarlab.internal` |
| `realm discover` | Check the domain can be found | `realm discover corp.omarlab.internal` |
| `realm join` | Join the server to the domain | `sudo realm join -U labadmin corp.omarlab.internal` |
| `realm list` | Show the domain and who can log in | `realm list` |
| `id` | Show a user's ID and groups | `id alice.khan` |
| `nano` | Edit a file (Ctrl+O, Enter to save, Ctrl+X to exit) | `sudo nano /etc/sssd/sssd.conf` |
| `systemctl restart` | Restart a service so it reads its new settings | `sudo systemctl restart sssd` |
| `realm permit -g` | Let one AD group log in | `sudo realm permit -g gg-linuxadmins` |
| `visudo -c` | Check the sudo files for mistakes | `sudo visudo -c` |
| `su -` | Log in as another user | `su - alice.khan` |

## What I found on linux01

- Ubuntu 24.04.5 LTS, kernel 7.0.0-1020-azure, x86-64, running on Hyper-V (Azure)
- 29G root disk, 8% used. 886Mi RAM, no swap
- 34 security updates installed on first boot

## Problems I hit and how I fixed them

| Problem | Fix |
| --- | --- |
| SSH said "Permission denied (publickey)" | Key wasn't in .ssh. Moved the .pem from Downloads to `$HOME\.ssh` and fixed its permissions with icacls |
| Typed `sudo apt update && sudo apt` (forgot `upgrade -y`) and got the apt help page | A command with no action prints its usage. Re-ran with `upgrade -y` |
| `realm deny -all` said "Unknown option" | Whole-word options need two dashes: `--all` |
| `nano` opened a blank file instead of sssd.conf | The slashes were missing from the path. Used `/etc/sssd/sssd.conf` |
| Azure wouldn't create the VM in UK or West Europe | Free account restrictions. Used Sweden Central and size B2ts_v2 |
