# Nilana VPS

One-command **SSH / Dropbear / SSL (Stunnel) / Squid / BadVPN-udpgw** installer with a user-management menu,
custom server banner, account expiry and optional one-device-per-account limiting.

* **Ubuntu 20.04 · 22.04 · 24.04** (x86_64 and ARM64)
* Tuned for **Oracle Cloud Always Free** VPS (AMD Micro and Ampere A1)

| Service       | Port(s)          |
|---------------|------------------|
| OpenSSH       | 22               |
| Dropbear      | 442, 555         |
| Stunnel (SSL) | 443 → 442, 445 → 555 |
| Squid         | 3128, 8000, 8080 |
| BadVPN-udpgw  | 7300 (127.0.0.1) |

## Installation commands

Log in to the VPS and run as root (`sudo -i` first on Oracle's `ubuntu` user):

### Full installer

```bash
wget -O install.sh https://raw.githubusercontent.com/saumyawasana1995-ui/NilanaVPS/main/install.sh
sudo bash install.sh
```

### Lite installer

```bash
wget -O install-lite.sh https://raw.githubusercontent.com/saumyawasana1995-ui/NilanaVPS/main/install-lite.sh
sudo bash install-lite.sh
```

### VLESS installer

```bash
wget -O install-vless.sh https://raw.githubusercontent.com/saumyawasana1995-ui/NilanaVPS/main/install-vless.sh
sudo bash install-vless.sh
```

Options: `--lite` · `--full` · `--no-squid` · `-y` (no questions) · `--no-upgrade` (skip `apt upgrade`) · `--update` (update an existing install,
keeps users/banner/settings) · `--reset-banner` · `--domain vpn.example.com` · `--no-reboot`.
Everything is logged to `/var/log/nilana-install.log`. The installer is safe to re-run.

## Uninstallation commands

Open the management menu:

```bash
sudo menu
```

Then choose **20) Uninstall Script**. You must type `UNINSTALL` to confirm.

You can also uninstall directly from the terminal:

```bash
sudo menu uninstall
```

To uninstall Nilana VLESS separately:

```bash
sudo vless uninstall
```

The uninstaller can optionally delete Nilana user accounts and remove the installed packages.

### Oracle Cloud: one manual step

Oracle blocks traffic **before** it reaches your VM, so the script cannot open this for you.
Console → *Networking → Virtual Cloud Networks → your VCN → Security Lists → Add Ingress Rules*:

* Source CIDR `0.0.0.0/0`, protocol **TCP**, destination ports `442,443,445,555,3128,8000,8080`
  (port 22 is already open).

The installer already opens the same ports in the VM's own firewall (Oracle Ubuntu images ship an
`iptables` REJECT rule that `ufw` does not override) and saves them so they survive a reboot.

## Lite edition (low RAM / CPU, login by IP)

No domain needed - everything works with the server IP. For small servers use **`install-lite.sh`**
(same code as `install.sh`, with the Lite profile switched on):

```bash
wget -O install-lite.sh https://raw.githubusercontent.com/saumyawasana1995-ui/NilanaVPS/main/install-lite.sh
sudo bash install-lite.sh
```

Add `--no-squid` on very small servers (saves ~26 MB and ports 3128/8000/8080). Lite is also available as
`install.sh --lite`; `--full` switches back. Updates keep the profile.

| | Full | Lite |
|---|---|---|
| `apt upgrade` at install | yes | no (faster, less RAM/disk) |
| Swap | - | 1 GB swap file if RAM < 1.9 GB and none exists (stops apt/build running out of memory) |
| Build tools (gcc, cmake…) for BadVPN | kept | removed again after the build (~250 MB disk) |
| Journal size | default | capped at 50 MB |
| Unused system services | untouched | ModemManager, udisks2, packagekit, fwupd, motd-news turned off (`systemctl unmask <name>` to undo) |
| Multi-login check interval | 10 s | 30 s |
| Domain option, speedtest-cli | yes | not installed / hidden |
| Everything else (all ports, users, banner, expiry, clean-up, OS update + reboot, repair, update, uninstall) | yes | yes |

Measured memory of the daemons (Ubuntu 24.04, x86): Dropbear 2.8 MB · Stunnel 8.6 MB · BadVPN 1.9 MB ·
Squid 26 MB → about **40 MB for the whole tunnel stack**, ~14 MB without Squid. The menu's session tool uses
~12 MB for a fraction of a second (≈35 ms CPU) per run. The rest of a server's RAM use is the operating system
itself (on Oracle images mostly the cloud agent) - menu → *25) System Resources* shows what is using memory.

## Use

Type `menu` (or `nilana`) as root:

```
 1) Ports List              9) Online Users
 2) Add User               10) Multi-login Limit ON/OFF
 3) Renew User             11) Services Status
 4) Delete User            12) Restart All Services
 5) Lock / Unlock User     13) Banner Settings
 6) Users List             14) Speedtest
 7) Expired Users          15) Monitor (htop)
 8) Active Users           16) Change User Password
17) Update Server IP       18) Repair Stunnel (SSL)
19) Update Script          20) Uninstall Script
21) Set / Change Domain    22) Auto Clean-up ON/OFF
23) Clean Up Now           24) Auto Reboot ON/OFF/Time
25) System Resources        0) Quit
```
(Lite hides *14 Speedtest* and *21 Domain*.)

Shortcuts: `menu update` · `menu uninstall` · `menu repair` · `menu domain` · `menu cleanup` · `menu resources`.

* **Auto clean-up** (daily 03:30, `nilana-cleanup`): removes unused packages and the apt cache, trims the journal
  (3 days / 100 MB), deletes rotated logs older than 7 days, empties single logs over 50 MB, deletes temp files
  untouched for 3 days and drops the page cache. It never touches user accounts or configuration. Log:
  `/var/log/nilana-cleanup.log`. Run it manually with menu → 23.
* **Auto reboot** (default **ON, every night at 00:00** server time, Asia/Colombo): first installs all available OS
  updates (`nilana-autoupdate`), then runs the clean-up and reboots. All tunnels drop for about a minute, then every
  service starts again by itself. Turn it off or change the time in menu -> 24 (or install with `--no-reboot`).
  Your choice survives script updates.
* **Auto OS update before reboot** (default **ON**): `nilana-autoupdate` refreshes the package lists, installs every
  available apt update (`apt-get upgrade --with-new-pkgs`, so new kernels are included; plus `snap refresh` when snapd
  exists), keeps your existing config files, repairs an interrupted dpkg once and retries. If the network, mirror or
  disk is a problem the update is skipped and the reboot still happens. It never does a release upgrade
  (e.g. 22.04 -> 24.04). Log: `/var/log/nilana-update.log`. Switch it off in menu -> 24 -> *3*, or run it right now
  with menu -> 24 -> *4) Update OS now* (or `sudo nilana-autoupdate --now`).
* **Set / Change Domain** stores your domain, checks that it really resolves to this VPS, shows it as the
  *Host* on every account card and re-issues the Stunnel certificate for that name (CN + SAN). Squid already
  accepts the domain, because it only checks that the destination is this server.
* **Repair Stunnel** rebuilds the certificate, config, systemd service and boot link from scratch and shows the
  log if it still fails. Manual check: `systemctl status nilana-stunnel` and `journalctl -u nilana-stunnel -n 30 --no-pager`.
* **Update Script** downloads `install.sh` from your GitHub, checks it, shows installed vs. available version and
  re-runs it in `--update` mode (your users, banner and settings are kept). Before publishing, set
  `UPDATE_URL_DEFAULT` near the top of `install.sh` to your raw URL
  (`https://raw.githubusercontent.com/saumyawasana1995-ui/NilanaVPS/main/install.sh`); otherwise the menu asks for it once.
  Only point it at a repository you control – the script runs as root.
* **Uninstall Script** (type `UNINSTALL` to confirm) removes services, menu, firewall rules and settings, and
  restores the original SSH config, banner and Squid config. Optionally deletes all Nilana accounts and the
  packages. Port 22 is never touched.
* Accounts are tunnel-only (`/bin/false`, no home directory). "Days" can be `30` or a date `2027-01-31`.
* Expired accounts are locked automatically (checked every 30 min) and disconnected.
* **Multi-login limit** (default OFF): when ON, only the newest connection of each account stays online.
  Admin accounts such as `ubuntu` are never touched.
* **Banner**: `/etc/issue.net` is shown by OpenSSH and Dropbear. Menu → *Banner Settings* switches between
  the colourful HTML banner (rendered by HTTP-tunnel apps) and a plain-text one, or lets you edit it.
  Keep it **under 2000 bytes** – Dropbear silently ignores larger banners.
* **Squid** only forwards `CONNECT` requests to this server itself (not an open proxy).
  If your public IP changes, run menu → *Update Server IP*.
* **BadVPN** listens on `127.0.0.1:7300` (use it *through* the SSH tunnel, "UDPGW 127.0.0.1:7300").
  To expose it publicly, set `UDPGW_LISTEN="0.0.0.0"` at the top of `install.sh` before installing.

## Using a domain

Create an **A record** `vpn.yourdomain.com → <VPS public IP>`, **DNS only** (on Cloudflare: grey cloud – a proxied
record cannot carry raw SSH), then run `menu → 21) Set / Change Domain` (or install with `--domain`).
Then use the domain instead of the IP as host in your tunnel app. Reserve the Oracle public IP
(*Reserved Public IP*) so the A record never goes stale.

**InfinityFree note:** their free subdomains (`*.rf.gd`, `*.infinityfreeapp.com` …) are tied to their web
hosting. Users report that free hosting offers no A-record editing (only a CNAME tool), and their staff say free
hosting is for real websites – so they are not a good fit for pointing at a VPS and may breach their terms.
Use a DNS service where you control the A record, e.g. a free subdomain from FreeDNS (afraid.org), ClouDNS
or DuckDNS, or your own domain with Cloudflare / registrar DNS.

## What was fixed compared with Debian_SSH_VPS_script

| Problem in the original | Fix |
|---|---|
| `apt-get install … python …` – package no longer exists on Ubuntu 20.04+, so the **whole** command failed | removed; Python 3 is used only where needed |
| `systemd-sysv-install enable stunnel4` fails: Ubuntu 22.04/24.04 ship the stunnel4 init script in a *disabled* state | Nilana never enables the distro init script; it masks it and runs its own unit |
| Stunnel not coming back after a reboot | unit has no start-rate limit and pre-start checks, boot-enable is verified (link created by hand if `systemctl enable` fails), firewall persistence is verified |
| `stunnel.conf` defined two sections both named `[dropbear]` | unique section names |
| `squid.conf` used `hierarchy_stoplist` / `manager` (removed in Squid ≥ 4) → Squid would not start | clean config valid on Squid 4, 5 and 6 |
| Squid ACL used `ifconfig` (not installed) → empty IP; and on Oracle the public IP is not on the NIC | public IP from the internet + private IP from `ip route`, both allowed |
| `rc.local` with a `/dev/nul` typo and useless NAT rules | proper `nilana-badvpn.service` |
| `ufw enable` (interactive prompt) – and ufw cannot beat Oracle's default iptables REJECT rule | ports inserted into iptables (or ufw if it is active) and persisted |
| Oracle cloud-init disables SSH password login | drop-in `00-nilana.conf` re-enables it and sets the banner |
| Ookla `packagecloud` repo script breaks on newer Ubuntu | `speedtest-cli` from apt |
| Interactive `needrestart` / dpkg prompts, apt lock held by unattended-upgrades | non-interactive mode, lock wait |
| Dangerous clean-up lines (`rm *.txt`, `apt purge bind*`, `rm /tmp/*.txt` in the menu) | removed |
| Menu quit after every action, accepted only day counts, listed wrong users | rewritten (loop, dates, only Nilana accounts) |
| Expiry not enforced by Dropbear; autokill needed `auth.log` and a 12-line cron spam | expiry timer + journald-based limiter (systemd timers) |
| Three near-identical scripts | one installer, features toggled in the menu |

## Tested

Verified in a clean **Ubuntu 24.04 x86_64** sandbox by running this installer and starting the daemons with the
generated unit commands: all 9 ports listen; SSH logins succeed through OpenSSH 22, Dropbear 442/555,
Stunnel 443/445 and Squid 3128/8000/8080 (each reaching the UDPGW port through the tunnel); the banner is
delivered; wrong passwords are rejected; Squid refuses foreign destinations; the installer is re-runnable.
The Dropbear options were also checked against the Ubuntu 20.04 and 22.04 Dropbear packages.
The sandbox has no running systemd, so unit start-up, the ARM build and the Oracle VCN rules were **not** exercised –
check `menu → Services Status` after installing.

## Credits & license

Apache-2.0 (see `LICENSE`). Derived from *Debian_SSH_VPS_script* by Tharuka Sandaruwan, which is based on
*AutoScriptVPS* by xiihaiqal. BadVPN by Ambroz Bizjak (`badvpn/` holds the 1.999.128 source as an offline fallback).
Use only on servers you own, and make sure your use complies with your provider's terms.
