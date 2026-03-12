# 🔥 Hardened Linux Firewall

> **Defense-in-depth `iptables` firewall configurations for Linux servers.**  
> Two editions: Static IP (bare metal / cloud VM) and Dynamic IP (VPN / no static connection).

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Shell](https://img.shields.io/badge/shell-bash-green.svg)
![Platform](https://img.shields.io/badge/platform-Linux-lightgrey.svg)
![iptables](https://img.shields.io/badge/firewall-iptables-red.svg)

---

## 📁 Repository Structure

```
hardened-firewall/
├── static-ip/
│   ├── firewall.sh          # Static IP server firewall
│   └── README.md            # Static IP setup guide
├── vpn-dynamic/
│   ├── firewall.sh          # VPN / dynamic IP firewall
│   └── README.md            # VPN setup guide
├── scripts/
│   ├── check_rules.sh       # Audit active iptables rules
│   ├── flush_all.sh         # Emergency: flush all rules (open state)
│   └── watch_logs.sh        # Live dropped packet monitor
├── docs/
│   ├── ATTACKS_COVERED.md   # Full attack coverage matrix
│   ├── TROUBLESHOOTING.md   # Common issues & fixes
│   └── SYSCTL_REFERENCE.md  # Kernel parameter explanations
├── .github/
│   └── ISSUE_TEMPLATE/
│       ├── bug_report.md
│       └── feature_request.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
└── README.md                ← You are here
```

---

## ⚡ Quick Start

### Option A — Static IP Server
```bash
git clone https://github.com/YOUR_USERNAME/hardened-firewall.git
cd hardened-firewall/static-ip

# Edit configuration at the top of the script
nano firewall.sh

sudo bash firewall.sh
```

### Option B — VPN / Dynamic IP
```bash
git clone https://github.com/YOUR_USERNAME/hardened-firewall.git
cd hardened-firewall/vpn-dynamic

# Edit VPN protocol, ports, and subnet
nano firewall.sh

sudo bash firewall.sh
```

---

## 🛡️ Which Edition Do I Need?

| Scenario | Edition |
|---|---|
| VPS / cloud server with a fixed public IP | **Static IP** |
| Home server, dynamic ISP IP, no static address | **VPN / Dynamic** |
| WireGuard, OpenVPN, or IPSec server | **VPN / Dynamic** |
| Corporate server, dedicated hosting | **Static IP** |
| Road warrior / laptop VPN client | **VPN / Dynamic** |

---

## 🔒 Attack Coverage

Both editions protect against:

| Attack Vector | Protection Method |
|---|---|
| SYN Flood | SYN cookies + rate limiting |
| Port Scanning | XMAS / NULL / FIN-URG-PSH packet drop |
| IP Spoofing | Martian address blocking + rp_filter |
| SSH Brute Force | Connection rate limiting per IP |
| ICMP Flood | Rate-limited to 2 req/sec |
| UDP Flood | Rate-limited to 100 pkt/sec |
| Fragmentation Attack | All fragmented packets dropped |
| TCP State Attacks | Invalid flag combinations dropped |
| ICMP Smurf | Broadcast echo ignore (kernel) |
| Redirect Attacks | ICMP/IP redirects disabled |
| OS Fingerprinting | TCP flag anomaly blocking |

**VPN Edition additionally protects against:**

| Attack Vector | Protection Method |
|---|---|
| IPv6 Leak / Bypass | Full IPv6 block |
| DNS Leak | DNS forced through VPN tunnel |
| VPN Dropout Exposure | Kill switch (all WAN blocked if tunnel drops) |
| Peer Flood on VPN Port | 30 conn/60s per IP rate limit |

---

## 🖥️ Compatibility

| OS | Tested |
|---|---|
| Ubuntu 20.04 / 22.04 / 24.04 | ✅ |
| Debian 11 / 12 | ✅ |
| CentOS 7 / 8 | ✅ |
| RHEL 8 / 9 | ✅ |
| Rocky Linux 8 / 9 | ✅ |
| Alma Linux | ✅ |

**Requirements:** `iptables`, `iptables-persistent` (or `netfilter-persistent`), root access.

```bash
# Ubuntu/Debian
sudo apt install iptables iptables-persistent

# CentOS/RHEL
sudo yum install iptables-services
sudo systemctl enable iptables
```

---

## ⚠️ Important Warnings

> **Test in a VM or cloud console session first — never run blindly over SSH.**

1. Read and edit the **CONFIGURATION** section at the top of each script before running.
2. For static IP edition: set `TRUSTED_SSH_IP` to your IP or risk lockout.
3. For VPN edition: ensure your VPN service is installed and configured before applying.
4. Rules persist across reboots via `iptables-persistent`.
5. Use `scripts/flush_all.sh` to emergency-reset to open state if locked out.

---

## 📜 License

MIT — see [LICENSE](LICENSE)

---

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Issues and PRs welcome.
