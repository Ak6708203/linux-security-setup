# Linux Security Setup

Basic security steps on my Ubuntu laptop.

## 1. Update the system
- Command: `sudo apt update && sudo apt upgrade -y`
- Why: old software has known bugs that attackers can use.

## 2. Turn on the firewall
- Commands: `sudo ufw enable`, `sudo ufw status verbose`
- Result: firewall is active, incoming connections are denied by default.

## 3. Check open ports
- Command: `ss -tuln`
- Result: most ports listen on localhost only. Port 5353 (mDNS) listens on all networks but is blocked by the firewall.

## 4. Check who has admin power
- Command: `getent group sudo`
- Result: only one user (my own account) is in the sudo group.

## 5. Check if SSH is running
- Command: `systemctl status ssh`
- Result: SSH service is not installed, so there is no remote login door.

## 6. Check automatic updates
- Command: `systemctl status unattended-upgrades`
- Result: the service is enabled and active, so security updates are handled automatically.

## What I learned
- How to update a Linux system and why it matters.
- How to turn on and check a firewall (UFW).
- How to read open ports with `ss -tuln`.
- How to check admin users, SSH, and automatic updates.

## Tools
Ubuntu Linux, terminal, UFW, systemctl
