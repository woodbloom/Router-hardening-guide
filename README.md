# Router Hardening Guide

> by [woodbloom](https://github.com/woodbloom)

![](https://img.shields.io/badge/OpenWRT-Recommended-00b894?style=flat-square&labelColor=0d1117)
![](https://img.shields.io/badge/pfSense%20%2F%20OPNsense-00b894?style=flat-square&labelColor=0d1117)
![](https://img.shields.io/badge/Fritz%21Box-Hardening-00b894?style=flat-square&labelColor=0d1117)
![](https://img.shields.io/badge/Mullvad%20Router-00b894?style=flat-square&labelColor=0d1117)
![](https://img.shields.io/badge/VLAN%20Segmentation-00b894?style=flat-square&labelColor=0d1117)

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=15&duration=2500&pause=900&color=00B894&center=true&vCenter=true&width=750&lines=OpenWRT+%2B+WireGuard+%2B+AdGuard+Home;pfSense+%2F+OPNsense+%2B+Suricata+IDS;VLAN+Segmentation+%E2%80%94+IoT+%2F+Guest+%2F+Trusted;DNS-over-HTTPS+at+Router+Level;Mullvad+Router+%2B+Privacy+DNS;Fritz%21Box+Hardening+%2B+Guest+Network)](https://github.com/woodbloom/Router-hardening-guide)

> Your router is the gateway to everything. If it's compromised, every device on your network is exposed. Most people leave routers on factory defaults for years — this guide fixes that.

---

## Table of Contents

- [Router OS Overview](#router-os-overview)
- [Compatible Hardware for OpenWRT](#compatible-hardware-for-openwrt)
- [OpenWRT — Full Setup & Hardening](#openwrt--full-setup--hardening)
- [AdGuard Home on OpenWRT](#adguard-home-on-openwrt)
- [WireGuard VPN on OpenWRT](#wireguard-vpn-on-openwrt)
- [pfSense — Setup & Hardening](#pfsense--setup--hardening)
- [OPNsense — Setup & Hardening](#opnsense--setup--hardening)
- [Mullvad Router](#mullvad-router)
- [Fritz!Box Hardening](#fritzbox-hardening)
- [Consumer Router General Hardening](#consumer-router-general-hardening)
- [Network Segmentation — VLANs](#network-segmentation--vlans)
- [DNS at Router Level](#dns-at-router-level)
- [Firewall Rules](#firewall-rules)
- [Intrusion Detection on Router](#intrusion-detection-on-router)
- [WiFi Security](#wifi-security)
- [Quick Reference](#quick-reference)

---

## Router OS Overview

| OS | Type | Privacy | Security | Skill Level | Notes |
|----|------|---------|---------|-------------|-------|
| **OPNsense** | Full firewall OS | High | High | Intermediate | Best for home lab — clean UI, active dev, Suricata built-in |
| **pfSense** | Full firewall OS | High | High | Intermediate | Industry standard, huge community, CE is free |
| **OpenWRT** | Router firmware | High | High | Intermediate | Runs on consumer routers, most flexible |
| **DD-WRT** | Router firmware | Medium | Medium | Beginner | Older, less maintained than OpenWRT |
| **Mullvad Router** | Privacy router | Very High | High | Beginner | Pre-configured VPN router, no setup needed |
| **GL.iNet** | Travel router | Medium-High | Medium | Beginner | OpenWRT-based, easy setup, travel-friendly |
| **Stock firmware** | Factory default | Low | Low | — | Never leave on default — always change settings |

---

## Compatible Hardware for OpenWRT

### Recommended Routers (Best Value)

| Router | Price | WiFi | Ports | Flash/RAM | Notes |
|--------|-------|------|-------|-----------|-------|
| **TP-Link Archer C7** | ~40€ | AC1750 | 4x GbE | 16MB/128MB | Classic, widely supported, cheap |
| **TP-Link TL-WR1043ND** | ~30€ | N450 | 4x GbE | 8MB/64MB | Budget pick, solid OpenWRT support |
| **Netgear R7800** | ~80€ | AC2600 | 4x GbE | 128MB/512MB | High performance, great for VPN routing |
| **Linksys WRT3200ACM** | ~100€ | AC3200 | 4x GbE | 256MB/512MB | Powerful, open-source friendly |
| **Linksys WRT1900ACS** | ~70€ | AC1900 | 4x GbE | 128MB/512MB | Strong OpenWRT support |
| **GL.iNet GL-MT3000** | ~80€ | AX3000 | 1x 2.5GbE | 256MB/1GB | WiFi 6, fast, OpenWRT-based out of box |
| **GL.iNet GL-AXT1800** | ~100€ | AX1800 | 1x GbE | 128MB/512MB | WiFi 6, VPN-focused, travel-friendly |
| **Asus RT-AC68U** | ~60€ | AC1900 | 4x GbE | 128MB/256MB | Popular, reliable OpenWRT support |
| **Banana Pi BPI-R3** | ~80€ | AX3000 | 5x 2.5GbE | SSD slot | Mini PC as router — very powerful |

### High Performance (Homelab/Office)

| Device | Use Case | Notes |
|--------|----------|-------|
| **Protectli VP2420** | pfSense/OPNsense | 4x 2.5GbE, fanless, x86 |
| **Protectli FW4B** | pfSense/OPNsense | 4x GbE, Intel NICs, fanless |
| **Topton N5105** | pfSense/OPNsense | 4x 2.5GbE, budget, good performance |
| **Raspberry Pi 4** | OpenWRT/OPNsense | Budget option, USB-NIC needed |
| **old PC/laptop** | pfSense/OPNsense | Any x86 machine with 2+ NICs works |

### Check OpenWRT Compatibility

```
https://openwrt.org/toh/start
Search your router model — check:
- Supported status (green = good)
- Flash size (min 8MB recommended, 16MB+ for AdGuard Home)
- RAM (min 64MB, 128MB+ recommended)
```

---

## OpenWRT — Full Setup & Hardening

### Installation

```bash
# 1. Download firmware for your router
https://openwrt.org/toh/start → search your model → download sysupgrade image

# 2. Flash via stock router web UI
# Router admin panel → Firmware update → upload OpenWRT .bin file
# Do NOT interrupt — takes 2-3 minutes

# 3. After flash: router IP is 192.168.1.1
# Username: root / Password: (empty — SET THIS FIRST)
```

### First Login & Basic Security

```bash
# Connect via SSH
ssh root@192.168.1.1

# Set root password IMMEDIATELY
passwd
# Enter strong password (will be used for web UI too)

# Update package lists and upgrade
opkg update
opkg list-upgradeable | cut -f 1 -d ' ' | xargs opkg upgrade

# Install essential packages
opkg install luci luci-ssl       # Web UI with HTTPS
opkg install nano vim            # Editors
opkg install curl wget           # Download tools
opkg install iptables ip6tables  # Firewall tools
opkg install htop                # Process monitor
opkg install tcpdump             # Network analysis
```

### Harden SSH

```bash
# /etc/dropbear/authorized_keys — add your SSH public key
cat ~/.ssh/id_ed25519.pub >> /etc/dropbear/authorized_keys
chmod 600 /etc/dropbear/authorized_keys

# /etc/config/dropbear
config dropbear
    option PasswordAuth    'off'    # Key only
    option RootPasswordAuth 'off'   # Disable password root login
    option Port            '2222'   # Change from default 22
    option Interface       'lan'    # Only accessible from LAN

/etc/init.d/dropbear restart
```

### Harden Web UI (LuCI)

```bash
# Enable HTTPS for LuCI
opkg install luci-ssl uhttpd-mod-tls
uci set uhttpd.main.redirect_https=1
uci set uhttpd.main.listen_http='0.0.0.0:80 [::]:80'    # Keep for redirect
uci set uhttpd.main.listen_https='0.0.0.0:443 [::]:443'
uci commit uhttpd
/etc/init.d/uhttpd restart

# Block LuCI from WAN
# /etc/config/uhttpd — already LAN only by default
# Verify: should NOT be accessible from internet
```

### Disable Unnecessary Services

```bash
# Disable telnet (insecure)
/etc/init.d/telnet disable
/etc/init.d/telnet stop

# Disable UPnP (security risk — lets apps open ports)
/etc/init.d/miniupnpd disable
/etc/init.d/miniupnpd stop

# Or configure UPnP to only allow specific devices if you need it
opkg install miniupnpd
# /etc/config/upnpd — set secure_mode to 1

# Check what's running
/etc/init.d/*/status 2>/dev/null | grep -v stopped
```

### Firewall Hardening

```bash
# /etc/config/firewall

# Default zones config — ensure WAN to LAN is REJECT not DROP
config defaults
    option syn_flood   1        # SYN flood protection
    option input       REJECT   # Reject unknown input
    option output      ACCEPT
    option forward     REJECT

config zone
    option name        wan
    option input       REJECT
    option output      ACCEPT
    option forward     REJECT
    option masq        1        # NAT
    option mtu_fix     1

config zone
    option name        lan
    option input       ACCEPT
    option output      ACCEPT
    option forward     ACCEPT

# Block common attack ports from WAN
config rule
    option name        'Block-NETBIOS'
    option src         wan
    option dest_port   '137-139 445'
    option target      DROP

config rule
    option name        'Block-Telnet'
    option src         wan
    option dest_port   23
    option target      DROP

config rule
    option name        'Block-FTP'
    option src         wan
    option dest_port   21
    option target      DROP

/etc/init.d/firewall restart
```

---

## AdGuard Home on OpenWRT

AdGuard Home blocks ads and trackers at the DNS level for your entire network.

```bash
# Install AdGuard Home
# Requires 16MB+ flash and 128MB+ RAM

# Download for your architecture (check: opkg print-architecture)
# mipsel_24kc = most TP-Link/Asus
# arm_cortex-a7 = newer routers

wget https://github.com/AdguardTeam/AdGuardHome/releases/latest/download/AdGuardHome_linux_mipsle.tar.gz
tar xzf AdGuardHome_linux_mipsle.tar.gz
mv AdGuardHome/AdGuardHome /usr/bin/

# Create init script
cat > /etc/init.d/adguardhome << 'EOF'
#!/bin/sh /etc/rc.common
START=99
USE_PROCD=1
start_service() {
    procd_open_instance
    procd_set_param command /usr/bin/AdGuardHome -s run
    procd_set_param respawn
    procd_close_instance
}
EOF
chmod +x /etc/init.d/adguardhome
/etc/init.d/adguardhome enable
/etc/init.d/adguardhome start

# Access setup wizard at http://192.168.1.1:3000
```

### AdGuard Home Configuration

```yaml
# AdGuard Home web UI:

DNS settings:
  Upstream DNS servers:
    - https://dns.mullvad.net/dns-query     # Primary
    - https://dns.quad9.net/dns-query        # Fallback
  
  Bootstrap DNS: 9.9.9.9 (used to resolve DoH servers initially)
  
  Enable DNSSEC: YES
  Enable filtering: YES

Blocklists to add:
  - https://adguardteam.github.io/AdGuardSDNSFilter/Filters/filter.txt
  - https://easylist.to/easylist/easyprivacy.txt
  - https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts
  - https://someonewhocares.org/hosts/zero/hosts
  - https://raw.githubusercontent.com/nicehash/NiceHashQuickMiner/master/build/dnsbl.txt

Client settings:
  → Add each device by MAC address
  → Set individual filtering rules per device
  → Log queries per device (useful for finding trackers)
```

### Point Router DNS to AdGuard Home

```bash
# Tell DHCP to give clients AdGuard Home as DNS server
uci set dhcp.@dnsmasq[0].port=5353      # Move dnsmasq to port 5353
uci set dhcp.@dnsmasq[0].noresolv=1
uci add_list dhcp.@dnsmasq[0].server='127.0.0.1#5353'
uci set network.lan.dns='192.168.1.1'
uci commit
/etc/init.d/dnsmasq restart
```

---

## WireGuard VPN on OpenWRT

Route all traffic from your entire network through WireGuard VPN.

```bash
opkg install wireguard-tools kmod-wireguard luci-proto-wireguard

# Generate keys on router
wg genkey | tee /etc/wireguard/private.key | wg pubkey > /etc/wireguard/public.key
cat /etc/wireguard/public.key   # Register this with your VPN provider

# /etc/config/network — add WireGuard interface
config interface 'wg0'
    option proto 'wireguard'
    option private_key '<YOUR_PRIVATE_KEY>'
    list addresses '10.2.0.2/32'

config wireguard_wg0
    option description 'Mullvad Server'
    option public_key '<SERVER_PUBLIC_KEY>'
    option endpoint_host 'de-ber-wg-001.mullvad.net'
    option endpoint_port '51820'
    list allowed_ips '0.0.0.0/0'
    list allowed_ips '::/0'
    option persistent_keepalive '25'

# /etc/config/firewall — add WireGuard zone
config zone
    option name 'vpn'
    option input 'REJECT'
    option output 'ACCEPT'
    option forward 'REJECT'
    list network 'wg0'

config forwarding
    option src 'lan'
    option dest 'vpn'     # Route LAN through VPN instead of WAN

# Kill switch — block all traffic if VPN drops
config rule
    option name 'Kill-Switch'
    option src 'lan'
    option dest 'wan'
    option target 'REJECT'    # Block LAN->WAN if VPN is down

uci commit
/etc/init.d/network restart

# Verify VPN is working
curl --interface wg0 ifconfig.me   # Should show VPN IP
```

### Per-Device VPN Policy (Split Routing)

```bash
# Some devices use VPN, others go direct
# Add IP sets for each policy

# Mark specific device IPs as "no VPN"
# /etc/config/firewall
config rule
    option name 'No-VPN-Gaming-PC'
    option src 'lan'
    option src_ip '192.168.1.50'    # Gaming PC IP
    option dest 'wan'
    option target 'ACCEPT'
    option family 'ipv4'
```

---

## pfSense — Setup & Hardening

pfSense is a full firewall/router OS running on dedicated x86 hardware.

### Hardware Requirements

```
Minimum:
  CPU: Intel/AMD x86-64 (64-bit required)
  RAM: 1GB (2GB+ recommended)
  Storage: 8GB SSD (16GB+ recommended)
  NICs: 2x (WAN + LAN minimum), Intel NICs preferred (best driver support)

Recommended hardware:
  Protectli VP2420  — 4x 2.5GbE, fanless, 8GB RAM, 128GB SSD
  Protectli FW4B    — 4x GbE, fanless, Intel NICs
  Any used thin client (Dell Optiplex, HP EliteDesk) with dual NICs
```

### Installation

```
1. Download pfSense CE from pfsense.org/download
2. Write to USB (Rufus / dd)
3. Boot from USB → Install to SSD
4. Follow installer (defaults are fine for most)
5. After boot: WAN = your internet port, LAN = 192.168.1.1
6. Web UI: https://192.168.1.1 → admin / pfsense → CHANGE PASSWORD
```

### pfSense Security Hardening

```
System → Advanced → Admin Access:
  Protocol: HTTPS only
  TCP port: 8443 (change from 443)
  Max processes: 2
  Login Protection: Enable
  Anti-lockout rule: Disable after setup (you'll manually allow your IP)

System → Advanced → Networking:
  Hardware checksum offloading: Disable (fixes issues with some NICs)
  IPv6: Disable if not needed

Firewall → Rules → WAN:
  Default: BLOCK ALL (pfSense does this by default)
  Only add specific allow rules

Firewall → Rules → LAN:
  Add rules to restrict outbound traffic if needed
  Block known malicious destinations
```

### pfSense — DNS over HTTPS

```
Services → DNS Resolver:
  Enable DNS Resolver: YES
  Listen port: 5353
  Enable DNSSEC: YES
  DNS Query Forwarding: Enable

Services → DNS Resolver → Custom Options:
  server:
    forward-zone:
      name: "."
      forward-addr: 194.242.2.2@853#dns.mullvad.net   # Mullvad DoT
      forward-addr: 9.9.9.9@853#dns.quad9.net         # Quad9 DoT
      forward-ssl-upstream: yes
```

### pfSense — Suricata IDS/IPS

```
Packages → Available Packages → Install Suricata

Services → Suricata → Interfaces → Add:
  Interface: WAN
  Enable: YES
  Block Offenders: YES (IPS mode — actually blocks attacks)

Services → Suricata → Global Settings:
  Install ETOpen rules: YES (Emerging Threats — free)
  Update Interval: 12 hours

Services → Suricata → WAN Rules:
  Enable: ET emerging-attack_response
  Enable: ET emerging-exploit
  Enable: ET emerging-malware
  Enable: ET emerging-scan
  Enable: ET emerging-web_server

After enabling — logs at Services → Suricata → WAN Alerts
```

---

## OPNsense — Setup & Hardening

OPNsense is pfSense's more actively developed fork with a better UI.

```
Download from: opnsense.org/download
Hardware requirements same as pfSense.
Default credentials: root / opnsense

Advantages over pfSense:
  - More frequent updates
  - Better UI
  - Zenarmor (next-gen firewall) integration
  - Deciso hardware partnership
  - OPNsense Business Edition available
```

### OPNsense Key Settings

```
System → Settings → Administration:
  HTTPS only
  Change port to 8443
  Enable 2FA (TOTP)

System → Firmware → Settings:
  Mirror: Select closest mirror
  Enable automatic updates for security patches

Firewall → Settings → Advanced:
  Kill states on gateway failure: YES (kill switch behavior)

Services → Unbound DNS:
  Enable DNSSEC: YES
  Enable DNS-over-TLS: YES
  DNS-over-TLS Servers: 194.242.2.2 (dns.mullvad.net)

Intrusion Detection (Suricata built-in):
  Services → Intrusion Detection → Administration
  Enable: YES, IPS mode: YES
  Download all Emerging Threats rulesets
```

---

## Mullvad Router

Mullvad offers pre-configured privacy routers — zero setup required.

```
Products:
  GL.iNet GL-MT3000 with Mullvad VPN pre-configured (~120€)
  Any GL.iNet router + Mullvad subscription

What it does:
  - Routes all traffic through Mullvad VPN automatically
  - Blocks non-VPN traffic (kill switch built-in)
  - DNS via Mullvad's no-log resolvers
  - SOCKS5 proxy option

Setup (GL.iNet with Mullvad):
  1. Router web UI → 192.168.8.1
  2. VPN → WireGuard Client
  3. Manage → Add Mullvad config
     (download WireGuard config from mullvad.net/en/account/wireguard-config)
  4. Enable VPN → Connect
  5. VPN Policy: Route all traffic through VPN

For maximum privacy:
  GL.iNet → AdGuard Home → Enable
  GL.iNet → DNS → Set to Mullvad DNS (194.242.2.2)
```

---

## Fritz!Box Hardening

Fritz!Box is the most common router in Germany (Telekom, Vodafone, etc.). Default settings are insecure — fix them.

### Basic Hardening

```
http://fritz.box or http://192.168.178.1

System → Fritz!Box Users:
  → Delete or disable the default "admin" account
  → Create new account with custom username
  → Set strong password (20+ characters)
  → Enable 2FA if available (Fritz!Box 7590 AX supports it)

System → Update → Auto-Update:
  → Enable automatic security updates
  → Check for updates weekly

Internet → MyFRITZ! Account:
  → Disable if you don't use remote access
  → If needed: enable only HTTPS access

Internet → Permit Access → Services:
  → FRITZ!Box Services: Disable all you don't use
  → Remote access via app: Disable unless needed
  → DNS rebind protection: Enable

Telephony (if applicable):
  → Disable internet telephony if not using it
```

### Fritz!Box — Guest Network

```
WLAN → Guest Access:
  → Enable separate guest network
  → Password: separate, strong password
  → Isolate guests from home network: YES
  → Limit to internet only: YES
  → Time limit if desired

HOME NETWORK ISOLATION:
  → Guest devices cannot see your printers, NAS, smart home devices
  → This is the most important setting for guest WiFi
```

### Fritz!Box — DNS Hardening

```
Home Network → Network → DNS Rebind Protection: Enable

For DoH — Fritz!Box doesn't support DoH natively on older firmware.
Options:
  1. Update to latest FRITZ!OS (7.5+ has limited DoH support)
  2. Set DNS to a filtering DNS (9.9.9.9 / 1.1.1.1) as stop-gap
  3. Add a Raspberry Pi running Pi-hole/AdGuard Home as DNS server
     → Home Network → Network → DNS Server → point to Pi IP

FRITZ!OS 7.50+ — encrypted DNS:
  Internet → DNS Rebind Protection:
  Enable DNS over TLS: Check if option available
```

### Fritz!Box — Firewall & Port Forwarding

```
Internet → Filters → Lists:
  → Enable child/content filter if you want domain blocking
  
Internet → Permit Access → Port Sharing:
  → AUDIT EVERY ENTRY
  → Delete any port forward you didn't set up
  → Common attack vector: attackers add port forwards to maintain access

Internet → Permit Access → Fritz!Box Services:
  → Ping: OFF
  → Stealth mode: ON (makes router invisible to internet scanners)

Firewall (Advanced):
  Home Network → Network → IPv4 Addresses:
  → Verify DHCP settings are correct
  → Check for unknown devices in device list
```

### Fritz!Box — VPN (WireGuard)

FRITZ!OS 7.50+ supports WireGuard natively:

```
Internet → Permit Access → VPN (WireGuard):
  → Add connection → Configure
  → Import WireGuard .conf file from Mullvad/ProtonVPN/IVPN
  → Enable "Route all internet traffic through VPN"

Or: Set up Fritz!Box AS a WireGuard server for remote access:
  → Allows you to securely access your home network from anywhere
  → Devices outside your home connect via VPN to get full LAN access
```

---

## Consumer Router General Hardening

For any router that doesn't support OpenWRT:

```
1. CHANGE DEFAULT PASSWORD
   → The #1 most critical step
   → Use 20+ character random password
   → Username: change from admin if possible

2. UPDATE FIRMWARE
   → Check manufacturer site for latest firmware
   → Enable auto-update if available
   → Outdated firmware = known CVEs = easy compromise

3. DISABLE REMOTE MANAGEMENT
   → Settings → Remote Management / WAN Access → OFF
   → This disables access to the admin panel from the internet

4. DISABLE UPnP
   → Security → UPnP → OFF
   → UPnP allows devices to open ports automatically — security risk

5. DISABLE WPS
   → Wireless → WPS → OFF
   → WPS PIN attacks (Pixie Dust) can recover WiFi password in seconds

6. USE WPA3 (or WPA2-AES minimum)
   → Wireless → Security → WPA3-Personal or WPA2-AES
   → Never use WEP, WPA, or WPA2-TKIP — all broken

7. CHANGE DEFAULT SSID
   → Don't use "FRITZ!Box 7590" or "TP-Link_2.4G_A3B2"
   → Custom name that doesn't reveal router brand/model

8. GUEST NETWORK
   → Enable separate guest WiFi with different password
   → Enable client isolation (guests can't talk to each other or your LAN)

9. DISABLE IPv6 if not needed
   → Many routers have poor IPv6 firewall defaults
   → If you don't need it, disable it

10. DNS
    → Change DNS from ISP default
    → Set to 9.9.9.9 (Quad9) or 1.1.1.1 (Cloudflare) minimum
    → Better: Pi-hole or AdGuard Home on a local device
```

---

## Network Segmentation — VLANs

Separate your network into isolated zones. Devices in one VLAN cannot reach another.

```
Recommended VLAN Structure:

VLAN 10 — Trusted (computers, phones you trust)
  → Full internet access
  → Can reach NAS/printer
  → Strict firewall rules

VLAN 20 — IoT (smart TVs, cameras, home automation, Alexa, etc.)
  → Internet access only (for updates/cloud features)
  → CANNOT reach VLAN 10 (no access to your computers)
  → CANNOT reach each other (client isolation)
  → Block all local network access

VLAN 30 — Guest (visitor phones/laptops)
  → Internet access only
  → CANNOT reach any other VLAN
  → Time-limited sessions if possible
  → Speed limited if needed

VLAN 40 — Management (router, switches, APs)
  → Access restricted to specific admin IP only
  → No internet access
```

### OpenWRT VLAN Setup

```bash
opkg install kmod-8021q

# /etc/config/network
config device
    option type '8021q'
    option ifname 'eth0'
    option vid '10'
    option name 'eth0.10'

config interface 'iot'
    option device 'eth0.20'
    option proto 'static'
    option ipaddr '192.168.20.1'
    option netmask '255.255.255.0'

# /etc/config/dhcp
config dhcp 'iot'
    option interface 'iot'
    option start '100'
    option limit '150'
    option leasetime '1h'

# /etc/config/firewall — IoT can reach internet but not LAN
config zone
    option name 'iot'
    option network 'iot'
    option input 'REJECT'
    option output 'ACCEPT'
    option forward 'REJECT'

config forwarding
    option src 'iot'
    option dest 'wan'        # Allow IoT to internet

config rule
    option name 'Block-IoT-to-LAN'
    option src 'iot'
    option dest 'lan'
    option target 'REJECT'  # Block IoT from reaching trusted devices
```

---

## DNS at Router Level

Set encrypted DNS for your entire network — every device benefits automatically.

### Option 1: AdGuard Home (Recommended)

See [AdGuard Home on OpenWRT](#adguard-home-on-openwrt) section above.

### Option 2: Pi-hole on a Raspberry Pi

```bash
# Run on Raspberry Pi connected to your router
curl -sSL https://install.pi-hole.net | bash

# Upstream DNS: Mullvad DoH (via cloudflared)
sudo apt install cloudflared
cloudflared tunnel run --url dns://localhost:5053

# Pi-hole settings → DNS → Custom: 127.0.0.1#5053

# Tell router to use Pi-hole as DNS
# Router DHCP settings → DNS Server → Pi IP address (192.168.1.x)
```

### Option 3: Router DoH directly

```bash
# OpenWRT — install https-dns-proxy for DoH
opkg install https-dns-proxy luci-app-https-dns-proxy

# Configure in LuCI:
# Services → HTTPS DNS Proxy
# Add Mullvad: https://dns.mullvad.net/dns-query
# Add Quad9: https://dns.quad9.net/dns-query

/etc/init.d/https-dns-proxy enable
/etc/init.d/https-dns-proxy start
```

---

## WiFi Security

```
Standard settings for any router:

Security Protocol:
  WPA3-Personal → Best
  WPA2-AES → Good (if WPA3 not available)
  WPA2/WPA3 mixed → Good (backward compatible)
  NEVER: WEP / WPA / WPA2-TKIP — all cracked

Disable these:
  WPS → OFF (Pixie Dust attack cracks WPS PIN in seconds)
  SSID broadcast → Can disable to hide network (minor security by obscurity)
  802.11r (Fast Roaming) → OFF if not using mesh network (can be exploited)

Channel and band:
  5GHz → Shorter range = harder to reach from street
  2.4GHz → Better range but more interference/attackers
  Consider: 5GHz for sensitive devices, 2.4GHz only where needed

Password:
  20+ random characters
  Change default SSID name (don't reveal router model)
  Never share WiFi password via SMS — use QR code or password manager
```

### Detect Unauthorized WiFi Clients

```bash
# Scan your network for unknown devices
nmap -sn 192.168.1.0/24

# On OpenWRT — check connected clients
cat /tmp/dhcp.leases
# Or LuCI → Status → Overview → Active DHCP Leases

# Check for unknown MAC addresses
# Register MAC of every device you own
# Anything unknown = investigate immediately
```

---

## Quick Reference

```
Best Router OS    →  OPNsense (x86) · OpenWRT (consumer) · pfSense (enterprise)
Best Hardware     →  Protectli (pfSense) · GL.iNet (OpenWRT/travel) · Netgear R7800
Privacy Router    →  Mullvad Router (GL.iNet) or GL.iNet + Mullvad WireGuard config
Fritz!Box         →  Change password · Disable WPS · Guest network · Auto-update
Consumer          →  Change password · Disable UPnP/WPS · WPA3 · Guest VLAN
VPN on Router     →  WireGuard (OpenWRT + wg-quick / pfSense / GL.iNet)
DNS               →  AdGuard Home + Mullvad DoH at router level
Ad blocking       →  AdGuard Home (router-level, all devices benefit)
IDS               →  Suricata on pfSense/OPNsense · Snort on OpenWRT
VLANs             →  Trusted / IoT / Guest / Management — minimum 3 zones
WiFi              →  WPA3 · No WPS · Separate guest SSID · 5GHz preferred
```

---

<div align="center">

> **Your router decides where every byte goes. Harden it.**

[![Device Guide](https://img.shields.io/badge/Device%20Hardening-read-00b894?style=flat-square&labelColor=0d1117)](https://github.com/woodbloom/Device-hardening-guide)
[![Server Guide](https://img.shields.io/badge/Server%20Hardening-read-00b894?style=flat-square&labelColor=0d1117)](https://github.com/woodbloom/Server-hardening-guide)
[![Mac Guide](https://img.shields.io/badge/Mac%20Hardening-read-00b894?style=flat-square&labelColor=0d1117)](https://github.com/woodbloom/Mac-hardening-guide)

</div>
