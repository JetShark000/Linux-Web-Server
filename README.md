# Linux Web Server (Azure, Ubuntu Server 24.04)

A hands-on Linux sysadmin project: building, securing and backing up a web server on an Ubuntu VM in Microsoft Azure, starting from scratch.

**Status:** in progress (started 20 Dec 2026)

## Goal

- Host a website on Nginx over HTTPS (Let's Encrypt)
- Harden the server: key-only SSH, no root login, UFW firewall, fail2ban, unattended security updates
- Automate a nightly backup with a Bash script and cron, and prove it by restoring the site from backup

## Environment

| Item | Value |
| --- | --- |
| Cloud | Microsoft Azure (free account) |
| VM | Standard B2ts_v2, Sweden Central |
| OS | Ubuntu Server 24.04.5 LTS, kernel 7.0.0-1020-azure |
| Access | SSH with a key pair, inbound SSH restricted by an NSG rule |
| Cost controls | Auto-shutdown at 23:00, budget alerts |

## Progress log

### Day 0: provision and first login (20 Dec 2026)

- Created the VM in Azure with SSH key authentication and auto-shutdown
- Fixed a failed first login (`Permission denied (publickey)`): the private key was still in Downloads. Moved it to `~\.ssh` and locked its permissions with `icacls`
- Patched the server on first boot: **34 security updates** installed with `sudo apt update && sudo apt upgrade -y`
- Checked the system with `hostnamectl`, `df -h` and `free -h`: 29 GB root disk (8% used), 886 MiB RAM, no swap

| SSH login after fixing the key | First patch run | System check |
| --- | --- | --- |
| ![SSH login](screenshots/01-ssh-login.png) | ![apt upgrade](screenshots/02-apt-upgrade.png) | ![System info](screenshots/03-system-info.png) |

### Day 1: Linux basics and Active Directory login (21 to 25 Dec 2026)

- Practised moving around the filesystem and creating and reading files
- Joined the server to my Active Directory domain, so only one admin group can log in with AD accounts and use `sudo`
- The domain side of this is in [azure-infra-recovery-lab](https://github.com/JetShark000/azure-infra-recovery-lab)

![Linux navigation practice](screenshots/04-linux-navigation.png)

### Next

- [ ] Linux basics: filesystem, files, users, permissions, packages, processes
- [ ] SSH hardening, UFW, systemd and journalctl
- [ ] Nginx with HTTPS
- [ ] Backup script and a tested restore

## Notes

My running cheat sheet of every command I learn is in [docs/linux-notes.md](docs/linux-notes.md).
