# Linux Server Hardening Guide

A beginner-friendly checklist for hardening an internet-facing Ubuntu/Debian server: SSH, firewall, kernel settings, automatic updates, mandatory access control, auditing and self-healing.

---

## Table of Contents
1. [Principles](#principles)
2. [SSH hardening](#ssh-hardening)
3. [Firewall with UFW](#firewall-with-ufw)
4. [Docker and the firewall](#docker-and-the-firewall)
5. [Kernel hardening with sysctl](#kernel-hardening-with-sysctl)
6. [Automatic security updates](#automatic-security-updates)
7. [AppArmor](#apparmor)
8. [Reducing attack surface](#reducing-attack-surface)
9. [Logging and auditing](#logging-and-auditing)
10. [Auditing your config with Lynis](#auditing-your-config-with-lynis)
11. [Self-healing services](#self-healing-services)
12. [Checklist](#checklist)

---

## Principles

- **Least privilege**: every user, service and container gets only what it needs.
- **Default deny**: block everything, then allow what is required.
- **Defence in depth**: assume one layer fails.
- **Verify, don't assume**: test every change from outside.
- **Keep it simple**: every extra moving part is something that can break or be abused.

## SSH hardening

`/etc/ssh/sshd_config.d/90-hardening.conf`:

```
Port 2222                       # pick your own; reduces log noise, not real security
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin prohibit-password   # or "no" + sudo user
PubkeyAuthentication yes
AllowUsers alice deploy
MaxAuthTries 3
MaxStartups 3:50:10
LoginGraceTime 20
AllowAgentForwarding no
AllowTcpForwarding no
X11Forwarding no

KexAlgorithms sntrup761x25519-sha512@openssh.com,curve25519-sha256,curve25519-sha256@libssh.org
Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com,aes128-gcm@openssh.com
MACs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com
```

```bash
sudo sshd -t && sudo systemctl reload ssh
```

**Always keep your current session open** and test a new login in a second terminal before closing it.

Client side:
- Use `ed25519` keys, **with a passphrase**, loaded in `ssh-agent`.
- Even better: a hardware key (`ssh-keygen -t ed25519-sk`), so the private key cannot be copied off the machine.
- One key per device; remove keys you no longer use from `authorized_keys`.

## Firewall with UFW

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 2222/tcp          # your SSH port
sudo ufw enable
sudo ufw status verbose
```

Optionally restrict SSH to known source addresses:
```bash
sudo ufw allow from 203.0.113.0/24 to any port 2222 proto tcp
```

## Docker and the firewall

Docker writes its own iptables rules and **published ports bypass UFW**. Options:

- Bind published ports to localhost by default in `/etc/docker/daemon.json`:
  ```json
  {
    "ip": "127.0.0.1",
    "live-restore": true,
    "no-new-privileges": true,
    "default-address-pools": [{ "base": "10.200.0.0/16", "size": 24 }]
  }
  ```
- Put your own filtering in the `DOCKER-USER` chain, which Docker evaluates before its own rules.
- Set `default-address-pools` so new Docker networks never overlap your VPN or LAN ranges.

## Kernel hardening with sysctl

`/etc/sysctl.d/99-hardening.conf`:

```
# network
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.all.accept_source_route = 0
net.ipv4.conf.all.log_martians = 1
net.ipv4.icmp_echo_ignore_broadcasts = 1
net.ipv4.tcp_syncookies = 1
net.ipv6.conf.all.accept_redirects = 0

# kernel
kernel.kptr_restrict = 2
kernel.dmesg_restrict = 1
kernel.unprivileged_bpf_disabled = 1
kernel.yama.ptrace_scope = 1
fs.protected_hardlinks = 1
fs.protected_symlinks = 1
fs.suid_dumpable = 0
```

```bash
sudo sysctl --system
```

If the server routes traffic (VPN, containers), keep `net.ipv4.ip_forward = 1`.

Disable rarely used network protocols:
```
# /etc/modprobe.d/blacklist-rare-net.conf
install dccp /bin/true
install sctp /bin/true
install rds /bin/true
install tipc /bin/true
```

## Automatic security updates

```bash
sudo apt install unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
```

Check `/etc/apt/apt.conf.d/50unattended-upgrades`, and decide whether automatic reboots are acceptable (`Unattended-Upgrade::Automatic-Reboot`). A kernel update is not active until reboot.

## AppArmor

AppArmor confines programs to the files and capabilities in their profile.

```bash
sudo aa-status                # loaded profiles, enforce vs complain
sudo aa-enforce /etc/apparmor.d/usr.sbin.unbound
```

Docker containers get the `docker-default` profile automatically.

## Reducing attack surface

```bash
ss -tulpn                     # what is listening?
systemctl list-unit-files --state=enabled
```

- Remove or disable every service you don't use.
- Bind internal services (databases, mail, admin panels) to `127.0.0.1`.
- Set `UMASK 027` in `/etc/login.defs`.
- Disable core dumps (`* hard core 0` in `/etc/security/limits.conf`).
- Hide service banners (e.g. Postfix `smtpd_banner = $myhostname ESMTP`).

## Logging and auditing

You can't investigate what you didn't record.

- Keep `journald` persistent (`Storage=persistent`) or ship logs off the host.
- Enable **auditd** for login, sudo and changes to critical files:
  ```bash
  sudo apt install auditd
  sudo auditctl -w /etc/ssh/sshd_config -p wa -k sshd
  sudo auditctl -w /root/.ssh/authorized_keys -p wa -k rootkeys
  ```
- File integrity monitoring with **AIDE** detects changed binaries and configs:
  ```bash
  sudo apt install aide && sudo aideinit
  sudo aide --check
  ```
- **fail2ban** needs logs to read; it does nothing if logging is off.
- Protect the logs: an attacker with root will try to delete them. Forward or encrypt them somewhere the server cannot rewrite.

## Auditing your config with Lynis

```bash
sudo apt install lynis
sudo lynis audit system --quick
```

Lynis gives a hardening index and a list of suggestions. Use it to find gaps, not as a score to maximise blindly.

## Self-healing services

systemd can restart failed services:

```ini
[Service]
Restart=on-failure
RestartSec=5
```

A **watchdog timer** can check and repair things systemd can't see (firewall rules, routes, a VPN interface):

```ini
# /etc/systemd/system/health-check.timer
[Timer]
OnBootSec=1min
OnUnitActiveSec=1min
[Install]
WantedBy=timers.target
```

Trade-offs:
- Self-healing that restores "known-good" files will also **undo legitimate changes** unless you update the known-good copy.
- Protect the known-good copies (root-only, ideally signed or checksummed), or an attacker's change becomes the new "good".
- Log every repair so you can see what is being fixed and why.
- More automation means more complexity; document every timer and script.

## Checklist

- [ ] SSH: keys only, passphrase on keys, `AllowUsers`, modern ciphers
- [ ] Firewall default deny, only needed ports open
- [ ] Docker ports not bypassing the firewall
- [ ] sysctl hardening applied
- [ ] Unattended security upgrades on, reboot plan for kernels
- [ ] AppArmor enforcing
- [ ] Persistent logs + auditd + AIDE
- [ ] No unnecessary listeners
- [ ] Lynis run and findings reviewed
- [ ] Backups tested (restore, not just backup)

---

## References
- CIS Ubuntu Linux Benchmark
- https://www.ssh-audit.com/
- https://cisofy.com/lynis/
- `man sshd_config`, `man ufw`, `man sysctl.d`
