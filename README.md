# Nilana VPS

Nilana VPS provides one-command installers for SSH tunneling, VLESS/Xray, and an optional web management panel.

> [!WARNING]
> The SSH tunnel and VLESS stacks both use TCP 443 by default. Install one stack per server unless you intentionally configure separate ports.

## Choose an installer

| Installer | What it installs | Best for |
|---|---|---|
| `install.sh` | OpenSSH, Dropbear, Stunnel, Squid, and BadVPN-udpgw | Traditional SSH tunnel servers |
| `install-lite.sh` | A reduced-resource version of the SSH tunnel stack | 1 GB RAM or low-resource VPS instances |
| `install-vless.sh` | Xray-core with VLESS + REALITY or VLESS + WebSocket/TLS | Modern VLESS/Xray deployments |
| `install-panel.sh` | Web dashboard and management panel | Servers already using Nilana VLESS |

## Supported platforms

- SSH stack: Ubuntu 20.04, 22.04, and 24.04, x86_64 or ARM64
- VLESS stack: Ubuntu 20.04, 22.04, 24.04, and 26.04, plus Debian 11 or newer, x86_64 or ARM64
- Panel: Python 3.8 or newer and systemd

Run installers as root or through `sudo`. Use a fresh server and current provider security settings when possible.

## SSH tunnel stack

The full installer creates the following services:

| Service | Listen port |
|---|---:|
| OpenSSH | 22 |
| Dropbear | 442, 555 |
| Stunnel | 443, 445 |
| Squid | 3128, 8000, 8080 |
| BadVPN-udpgw | 7300 on localhost |

```bash
curl -fsSLo install.sh https://raw.githubusercontent.com/saumyawasana1995-ui/NilanaVPS/main/install.sh
sudo bash install.sh
```

Low-resource installation:

```bash
curl -fsSLo install-lite.sh https://raw.githubusercontent.com/saumyawasana1995-ui/NilanaVPS/main/install-lite.sh
sudo bash install-lite.sh
```

Useful options:

```bash
sudo bash install.sh --no-squid
sudo bash install.sh --lite
sudo bash install.sh --update
sudo bash install.sh --help
```

Manage the SSH installation with `menu`. Update and uninstall options are also documented in [COMMANDS.md](COMMANDS.md).

## VLESS stack

The default REALITY mode does not require a domain or certificate:

```bash
curl -fsSLo install-vless.sh https://raw.githubusercontent.com/saumyawasana1995-ui/NilanaVPS/main/install-vless.sh
sudo bash install-vless.sh
```

WebSocket/TLS mode:

```bash
sudo bash install-vless.sh --mode ws --domain vpn.example.com
```

Update an existing installation while preserving users and settings:

```bash
curl -fsSLo install-vless.sh https://raw.githubusercontent.com/saumyawasana1995-ui/NilanaVPS/main/install-vless.sh
sudo bash install-vless.sh --update
```

Manage users and view links:

```bash
vless
# or
nilana-vless
```

See [README-VLESS.md](README-VLESS.md) for transport modes, menu commands, and network/exit configuration.

## Nilana web panel

Install VLESS first, then install the optional panel:

```bash
curl -fsSLo install-panel.sh https://raw.githubusercontent.com/saumyawasana1995-ui/NilanaVPS/main/install-panel.sh
sudo bash install-panel.sh
```

The panel provides:

- CPU, RAM, disk, network, and Xray status
- VLESS user creation, renewal, lock, deletion, links, and QR codes
- Per-user traffic and service logs
- OS and Xray updates
- Scheduled cleanup and reboot
- Auto-Fix checks and optional maintenance tools

By default, the panel listens only on `127.0.0.1` and is reachable through an SSH tunnel printed at the end of installation.

```bash
ssh -L PANEL_PORT:127.0.0.1:PANEL_PORT ubuntu@SERVER_IP
```

Keep the SSH session open and browse to `http://127.0.0.1:PANEL_PORT`.

To expose the panel publicly with a self-signed HTTPS certificate:

```bash
sudo bash install-panel.sh --public --port 8443
```

Then open `https://SERVER_IP:8443`.

For HTTPS with a free Let's Encrypt certificate:

```bash
sudo bash install-panel.sh --domain panel.example.com --email you@example.com
```

TCP 80 must be available for issuance and renewal, and TCP 8443 or the selected port must be allowed through the provider firewall.

Common panel commands:

```bash
nilana-panel info
nilana-panel passwd
systemctl status nilana-panel
journalctl -u nilana-panel -n 50 --no-pager
sudo bash install-panel.sh --uninstall
```

Full panel options and maintenance details are in [README-PANEL.md](README-PANEL.md).

## Cloud firewall

Provider firewalls are separate from server firewalls and usually block traffic before it reaches the VPS.

Allow only the ports used by the selected stack:

```text
SSH stack: 22, 442, 443, 445, 555, 3128, 8000, 8080
VLESS:     443
Panel:     8443 or a custom public panel port
Let's Encrypt: 80
```

In Oracle Cloud, add ingress rules under:

**Networking > Virtual Cloud Networks > VCN > Security Lists > Ingress Rules**

Restrict sources to trusted ranges whenever the service does not require global public access.

## Uninstall

SSH stack:

```bash
sudo menu uninstall
```

VLESS stack:

```bash
sudo vless uninstall
```

Panel only:

```bash
sudo bash install-panel.sh --uninstall
```

## Security

- Private panel mode with an SSH tunnel is recommended.
- Use a strong, unique panel password.
- Never expose Xray's local statistics API on port 10085.
- Restrict public HTTPS services to trusted source ranges where practical.
- Use only servers and domains you own or are authorized to operate.
- Keep Ubuntu or Debian security updates enabled.

## Documentation

- [Installation and uninstallation commands](COMMANDS.md)
- [VLESS, REALITY, WebSocket, and exit routing](README-VLESS.md)
- [Web panel and maintenance features](README-PANEL.md)
- [Network fixes and troubleshooting](README-NETWORK.md)

## License

Apache-2.0. See [LICENSE](LICENSE).
