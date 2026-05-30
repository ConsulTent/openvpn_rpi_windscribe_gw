# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Raspberry Pi VPN gateway setup project. A single bash script (`setup_vpn_gateway.sh`) configures a Raspberry Pi with dual NICs (eth0 + eth1) to route LAN client traffic through a Windscribe OpenVPN tunnel while keeping the Pi's own traffic on the normal LAN gateway.

## Key Commands

```bash
# Install (requires root)
sudo bash setup_vpn_gateway.sh

# Uninstall (reverses all changes)
sudo bash setup_vpn_gateway.sh --uninstall

# Verify after install
sudo systemctl status openvpn-client@windscribe
ip addr show tun0
ip route show table 200
```

## Architecture

The script performs a 6-step setup:

1. **eth1 configuration** — Creates a static NetworkManager connection (`eth1-static`) on 192.168.0.6/24 with no default route
2. **Policy routing** — Two custom routing tables (`eth1rt`=100, `vpntunnel`=200) plus a NetworkManager dispatcher script to reapply rules on eth1-up
3. **OpenVPN client** — Copies `Windscribe-StaticIP.ovpn` to `/etc/openvpn/client/windscribe.conf` with `route-nopull` and custom `tun-up.sh`/`tun-down.sh` scripts that manage table 200
4. **systemd service** — Enables `openvpn-client@windscribe` with a restart-on-failure drop-in
5. **iptables** — Mangle marks (0x1) subnet traffic for VPN routing, MASQUERADE on tun0, FORWARD kill switch (default DROP), DNAT port forwarding from VPN static port to a LAN target
6. **IP forwarding** — Persisted via `/etc/sysctl.d/50-vpn-gateway.conf`

## Network Layout

- **eth0** (192.168.0.5) — Pi's management interface, routes via LAN gateway 192.168.0.1
- **eth1** (192.168.0.6) — Gateway interface for VPN clients; clients set this as their default gateway
- **tun0** — Windscribe VPN tunnel to <static VPN ip>
- **Port forwarding** — VPN static port 12345 → LAN host 192.168.0.35:12345

## Configuration

User-editable variables are at the top of `setup_vpn_gateway.sh`: `VPN_USER`, `VPN_PASS`, `VPN_REMOTE`, `ETH0_IP`, `ETH1_IP`, `SUBNET`, `LAN_GW`, `VPN_STATIC_PORT`, `LOCAL_DEST`.

## Important Notes

- `Windscribe-StaticIP.ovpn` contains embedded CA cert and TLS auth key — do not commit credentials or auth.txt
- The kill switch works by setting FORWARD policy to DROP; traffic only flows when tun0 is up and the mark-based rules are active
- Both NICs share the same 192.168.0.0/24 subnet, which is why policy routing and ARP filtering are required
