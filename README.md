# Raspberry Pi 4 VPN Gateway

This was built for Debian GNU/Linux 13 (trixie) on the Raspberry Pi 4 with a USB Ethernet adapter.

A single bash script that configures a Raspberry Pi with dual NICs to route LAN client traffic through a Windscribe OpenVPN tunnel, while keeping the Pi's own traffic on the normal LAN gateway.

## Network Layout

| Interface | IP | Role |
|-----------|------|------|
| **eth0** | 192.168.0.5 | Pi management — routes via LAN gateway 192.168.0.1 |
| **eth1** | 192.168.0.6 | Gateway for VPN clients — clients set this as their default gateway |
| **tun0** | (assigned) | Windscribe VPN tunnel |

Port forwarding: VPN static port 12345 → LAN host 192.168.0.35:12345

## Prerequisites

- Raspberry Pi with two Ethernet interfaces (built-in + USB adapter) running [Raspberry Pi OS Lite](https://www.raspberrypi.com/documentation/computers/os.html) (headless, no desktop). Flash with [Raspberry Pi Imager](https://www.raspberrypi.com/software/) and enable SSH during setup.
- A [Windscribe](https://windscribe.com/) account with a static IP add-on
- A `.ovpn` config file from Windscribe (placed in the repo root as `Windscribe-StaticIP.ovpn`)

## Not PiVPN

This project is a VPN **gateway** — it routes LAN clients' traffic *through* a commercial VPN tunnel to the internet. Devices on your network point to the Pi as their default gateway and all their traffic exits via the VPN.

[PiVPN](https://www.pivpn.io/) solves a different problem: it turns a Pi into a VPN **server** so you can access your home network remotely from outside.

## Configuration

User-editable variables are at the top of `setup_vpn_gateway.sh`:

| Variable | Description |
|----------|-------------|
| `VPN_USER` / `VPN_PASS` | Windscribe credentials |
| `VPN_REMOTE` | VPN server hostname |
| `ETH0_IP` / `ETH1_IP` | Pi's two NIC addresses |
| `SUBNET` | LAN subnet (default `192.168.0.0/24`) |
| `LAN_GW` | LAN gateway (default `192.168.0.1`) |
| `VPN_STATIC_PORT` | Windscribe static IP port |
| `LOCAL_DEST` | LAN host for port forwarding |

## Installation

```bash
sudo bash setup_vpn_gateway.sh
```

Verify after install:

```bash
sudo systemctl status openvpn-client@windscribe
ip addr show tun0
ip route show table 200
```

## Uninstallation

Reverses all changes made by the installer:

```bash
sudo bash setup_vpn_gateway.sh --uninstall
```

## How It Works

The script performs a 6-step setup:

1. **eth1 static connection** — Creates a NetworkManager connection on eth1 with a static IP and no default route
2. **Policy routing** — Adds custom routing tables (`eth1rt`=100, `vpntunnel`=200) and a dispatcher script to reapply rules when eth1 comes up
3. **OpenVPN client** — Installs the `.ovpn` config with `route-nopull` and custom up/down scripts that manage the VPN routing table
4. **systemd service** — Enables `openvpn-client@windscribe` with a restart-on-failure drop-in
5. **iptables firewall** — Marks subnet traffic for VPN routing, masquerades on tun0, sets a kill switch (FORWARD DROP when tunnel is down), and configures DNAT port forwarding
6. **IP forwarding** — Enables and persists `net.ipv4.ip_forward`

Both NICs share the same subnet, so policy routing and ARP filtering are required to keep traffic on the correct interface.

## Security Notes

- The `.ovpn` file contains embedded CA certs and TLS auth keys — do not commit it
- `auth.txt` (created by the script) contains VPN credentials — do not commit it
- The kill switch drops all forwarded traffic when the VPN tunnel is down, preventing leaks
