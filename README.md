# Nilana VPS

One-command VPS installers for Ubuntu 20.04, 22.04, and 24.04 with an optional web management panel.

## SSH tunnel stack

Installs OpenSSH, Dropbear, Stunnel, Squid, BadVPN-udpgw, and an account-management menu.

| Service | Port |
|---|---|
| OpenSSH | 22 |
| Dropbear | 442, 555 |
| Stunnel | 443, 445 |
| Squid | 3128, 8000, 8080 |
| BadVPN-udpgw | 7300 (localhost) |

```bash
curl -fsSLo install.sh https://raw.githubusercontent.com/saumyawasana1995-ui/NilanaVPS/main/install.sh
sudo bash install.sh
```

Lite installation:

```bash
curl -fsSLo install-lite.sh https://raw.githubusercontent.com/saumyawasana1995-ui/NilanaVPS/main/install-lite.sh
sudo bash install-lite.sh
```

Add `--no-squid` to avoid installing Squid.

## VLESS stack

Installs Xray-core with VLESS + REALITY on TCP 443 by default.

```bash
curl -fsSLo install-vless.sh https://raw.githubusercontent.com/saumyawasana1995-ui/NilanaVPS/main/install-vless.sh
sudo bash install-vless.sh
```

WebSocket/TLS mode:

```bash
sudo bash install-vless.sh --mode ws --domain vpn.example.com
```

Update an existing VLESS installation:

```bash
curl -fsSLo install-vless.sh https://raw.githubusercontent.com/saumyawasana1995-ui/NilanaVPS/main/install-vless.sh
sudo bash install-vless.sh --update
```

## Nilana VPS Panel

The optional Nilana Panel provides a dashboard, VLESS user management, traffic statistics, QR links, maintenance tools, and service monitoring.

> The panel requires a working Nilana VLESS installation. Do not install the VLESS and SSH/Stunnel stacks together because both normally use TCP 443.

### Panel installation

Install VLESS first, then run:

```bash
curl -fsSLo install-vless.sh https://raw.githubusercontent.com/saumyawasana1995-ui/NilanaVPS/main/install-vless.sh
sudo bash install-vless.sh

curl -fsSLo install-panel.sh https://raw.githubusercontent.com/saumyawasana1995-ui/NilanaVPS/main/install-panel.sh
sudo bash install-panel.sh
```

By default, the panel is private and listens only on `127.0.0.1`. The installer prints a random panel port, the initial password, and the SSH tunnel command.

### Private panel access

On the VPS, the installer prints a command similar to:

```bash
ssh -L PANEL_PORT:127.0.0.1:PANEL_PORT ubuntu@SERVER_IP
```

Keep the SSH session open, replacing `PANEL_PORT` and `SERVER_IP` with the values printed by the installer, then open:

```text
http://127.0.0.1:PANEL_PORT
```

Use this private mode whenever possible.

### Public HTTPS with a self-signed certificate

```bash
sudo bash install-panel.sh --public --port 8443
```

Open:

```text
https://SERVER_IP:8443
```

Allow TCP 8443 in the Oracle VCN security list or the VPS provider's firewall. The browser will warn because the certificate is self-signed.

### Public HTTPS with Let's Encrypt

Point a DNS A record to the VPS public IP, then run:

```bash
sudo bash install-panel.sh --domain panel.example.com --email you@example.com
```

The panel uses TCP 8443 by default. TCP 80 must be available for the certificate challenge and renewal, and TCP 8443 must be allowed in the cloud firewall.

### Panel installer options

```text
--public               Public HTTPS with a self-signed certificate
--port PORT            Panel port from 1024–65535
--domain HOSTNAME      Public HTTPS with Let's Encrypt
--email ADDRESS        Let's Encrypt contact email
--password PASSWORD    Initial password (at least 8 characters)
--uninstall            Remove the panel, retaining VLESS
--help                 Show installer help
```

The installer preserves an existing panel password and settings during reinstallation.

### Update or uninstall the panel

```bash
# Update VLESS and panel
curl -fsSLo install-vless.sh https://raw.githubusercontent.com/saumyawasana1995-ui/NilanaVPS/main/install-vless.sh
curl -fsSLo install-panel.sh https://raw.githubusercontent.com/saumyawasana1995-ui/NilanaVPS/main/install-panel.sh
sudo bash install-vless.sh --update
sudo bash install-panel.sh

# Uninstall only the panel
sudo bash install-panel.sh --uninstall
```

### Panel management

```bash
nilana-panel info
nilana-panel passwd
systemctl status nilana-panel
journalctl -u nilana-panel -n 50 --no-pager
```

The panel also provides timezone settings, scheduled cleanup and reboot, OS/Xray updates, and Auto-Fix tools.

## Uninstall

```bash
sudo menu uninstall
# or open sudo menu and choose 20) Uninstall Script

sudo vless uninstall
```

Do not install the SSH tunnel stack and VLESS stack on the same server without a deliberate port configuration, because both use TCP 443 by default.

## Oracle Cloud firewall

Oracle blocks traffic before it reaches the VPS. Add the required TCP ingress ports in:

**Networking → Virtual Cloud Networks → VCN → Security Lists → Ingress Rules**

SSH stack ports:

```text
22, 442, 443, 445, 555, 3128, 8000, 8080
```

Panel public HTTPS ports:

```text
8443 (or the selected panel port)
80 (only for Let's Encrypt certificate issuance and renewal)
```

Use source `0.0.0.0/0` only for services that need public access; restrict trusted services where possible.

## Security notes

- Private panel mode with an SSH tunnel is recommended.
- Use a strong panel password and HTTPS when exposing the panel publicly.
- Never expose Xray's local statistics API at `127.0.0.1:10085`.
- Restrict public panel access to trusted IP ranges whenever possible.
- Use only servers you own and follow your provider's terms.

## License

Apache-2.0. See [LICENSE](LICENSE).
