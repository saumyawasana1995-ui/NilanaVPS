# Nilana Panel

Optional web management panel for the Nilana VLESS server. It provides a dashboard (CPU, RAM, disk and network), VLESS user management (add, renew, lock, delete), links and QR codes, per-user traffic, service logs/restarts, maintenance scheduling and system/Xray updates.

The panel requires Nilana VLESS (`install-vless.sh`) and Python 3.8 or newer. It is not a standalone panel and does not manage the SSH/Dropbear/Stunnel stack. Do not install the VLESS and SSH/Stunnel stacks together on the same port 443.

## Ubuntu versions

The VLESS installer lists Ubuntu 20.04, 22.04, 24.04 and 26.04, plus Debian 11 or newer. Ubuntu 20.04 is an older release and requires Ubuntu Pro/ESM for security maintenance after standard support ended. New installs should use a currently supported Ubuntu LTS; use the older versions only when needed and keep their security updates enabled. The panel installer checks for Python 3.8+ and depends on systemd.

## Install commands

Run as root, or prefix commands with `sudo`. First install VLESS, then install the panel:

```bash
curl -fsSLo install-vless.sh https://raw.githubusercontent.com/saumyawasana1995-ui/NilanaVPS/main/install-vless.sh
sudo bash install-vless.sh

curl -fsSLo install-panel.sh https://raw.githubusercontent.com/saumyawasana1995-ui/NilanaVPS/main/install-panel.sh
sudo bash install-panel.sh
```

The default panel mode is private: it listens on `127.0.0.1` and is reachable only through an SSH tunnel. The installer prints the port and tunnel command when it finishes.

### Private access (recommended)

Use the SSH tunnel command printed by the installer. The general format is:

```bash
ssh -L PANEL_PORT:127.0.0.1:PANEL_PORT ubuntu@SERVER_IP
```

Keep that SSH session open, then visit `http://127.0.0.1:PANEL_PORT` in your browser. Replace `PANEL_PORT` and `SERVER_IP` with the values for your server. Use your actual SSH account name if it is not `ubuntu`.

### Public HTTPS access

To expose the panel directly, use HTTPS with a self-signed certificate and choose a high port:

```bash
sudo bash install-panel.sh --public --port 8443
```

Open `https://SERVER_IP:8443`. A self-signed certificate causes a browser warning. You must also allow the chosen TCP port in your cloud firewall/security group; the installer can configure the server firewall but cannot configure the provider firewall.

For a trusted Let's Encrypt certificate, point a DNS A record at the VPS, make sure TCP port 80 is available and permitted, then run:

```bash
sudo bash install-panel.sh --domain panel.example.com --email you@example.com
```

The panel uses TCP 8443 by default in domain mode. The A record must resolve to this VPS, and TCP 8443 must be permitted in the cloud firewall. Port 80 is used for certificate issuance and renewal.

### Installer options

```text
--public               Listen publicly over HTTPS using a self-signed certificate
--port PORT            Select a panel TCP port (1024-65535; port 443 is reserved for VLESS)
--domain HOSTNAME      Configure public HTTPS with Let's Encrypt (default panel port: 8443)
--email ADDRESS        Contact email for Let's Encrypt
--password PASSWORD    Set the initial panel password (at least 8 characters)
--uninstall            Remove the panel without removing VLESS
--help                 Show installer options
```

If no initial password is specified, the installer generates one and prints it at the end. Save it securely and change it after signing in. Re-running the installer preserves the current panel password and port unless a new port is specified.

## Upgrade

Download the current scripts into the same directory and run:

```bash
sudo bash install-vless.sh --update
sudo bash install-panel.sh
```

The panel installer updates the VLESS installation when needed to add the traffic statistics API. Existing VLESS users and panel password are retained.

## Performance tab (low RAM and updates)

Built for small servers such as a 1 GB Oracle VPS. Every switch is reversible and the memory card shows the effect live.

- **Apply recommended setup**: compressed RAM swap (zram, with a swap file as fallback), log size limit, memory tuning and stopping services a VPN server does not need.
- **Compressed RAM swap / Swap file / Limit log size / Memory tuning**: individual switches.
- **Stop unneeded background services**: Modem Manager, udisks2, PackageKit, fwupd, apport and the login news timers.
- **Stop snap and Oracle Cloud Agent**: frees the most memory on Oracle images. The Oracle console then loses monitoring, Bastion and Run Command. SSH and the VPN keep working.
- **Stop automatic Ubuntu updates**: masks the apt daily timers and unattended-upgrades and sets apt to never refresh by itself. The scheduled reboot in Maintenance then skips its OS update step. Manual updates from the Update tab still work.
- **Keep the current kernel**: holds kernel packages so even a manual update cannot replace the kernel.

## Manage and configure

```bash
nilana-panel info                 # show panel bind mode, TLS and port
nilana-panel passwd               # set a new panel password
systemctl status nilana-panel
journalctl -u nilana-panel -n 50 --no-pager
sudo bash install-panel.sh --uninstall
```

The web panel's Settings and Maintenance pages configure the panel password, timezone, scheduled reboot and cleanup. The scheduled reboot can install all OS (apt) updates first (Maintenance > Scheduled reboot > *Install all OS updates just before rebooting*, on by default); if the update fails or the network is down, the reboot still happens. The result is shown in the Update tab (*Last update*). For a forgotten password, run `nilana-panel passwd` as root. The panel can also update system packages and Xray; review update status and logs in the Update page.

## Security notes

- Private mode is recommended. For remote use, an SSH tunnel avoids exposing the panel port publicly.
- If using public mode, use a strong unique password, HTTPS, and restrict the cloud firewall source range to trusted addresses where practical.
- Domain mode requires a DNS A record pointing to this server, TCP 80 reachable for Let's Encrypt, and TCP 8443 (or your selected panel port) allowed for browser access.
- Never expose the local Xray statistics API (`127.0.0.1:10085`) to the public internet.
- The panel uses password hashing, session cookies, login throttling, request-origin checks and a restrictive Content Security Policy.

## Auto-Fix (Server tab)
Scans the VLESS service log (last 10 min) and the running services every time you open the Server tab, and lists problems with a one-click fix:
port 443 taken by another program (Stunnel is freed automatically), invalid Xray config (rebuilt and tested), service down or not listening,
missing firewall rule, DNS or internet down, full disk, failed Nilana services. Switch "Fix automatically" on to let the panel apply the
safe fixes itself every minute (max 3 tries per fix per hour; history is shown under "Recent fixes"). Programs such as nginx are never
stopped automatically - you get a button that asks first. Update an existing panel with `bash install-panel.sh` again.

### Gemini AI helper (optional)
Server tab > Auto-Fix > "Gemini AI helper" > paste a Gemini API key. The key is stored only in /etc/nilana-panel/ai.key (mode 600).
When a serious problem is not solved by the built-in rules, the panel sends Gemini the findings, service states and the last log lines
(UUIDs, links, IPs, passwords and keys are masked first) and applies the fixes Gemini chooses - but only from the fixed allow-list
(restart, rebuild config, free port, firewall, cleanup, DNS, network repair, reset a Nilana unit). Gemini can never run its own commands,
and "stop the program using the port" always needs your click. Limits: 6 Gemini calls per hour, same problem at most every 10 minutes.
Switch "Auto" off to disable it, or "Remove key" to delete the key.
