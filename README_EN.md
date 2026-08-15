# Clash Subscription Converter & Client Setup Guide

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/CG-spring/clash-subscription-tools.svg?style=flat-square)](https://github.com/CG-spring/clash-subscription-tools/stargazers)

> The complete, practical guide to converting proxy subscriptions into Clash-compatible configuration files and setting up clients on every major platform.
>
> Supports all major proxy protocols: **Clash / V2Ray / Trojan / Shadowsocks** across **Windows, macOS, Linux, Android, and iOS**.

**English** | **[中文版](README.md)**

---

## Table of Contents

- [Subscription Converter Tools](#subscription-converter-tools)
- [Platform Client Downloads](#platform-client-downloads)
- [Understanding the Clash Config File](#understanding-the-clash-config-file)
- [Rule-Provider System](#rule-provider-system)
- [Proxy Group Strategies](#proxy-group-strategies)
- [Advanced Topics](#advanced-topics)
- [Troubleshooting](#troubleshooting)
- [Recommended Airports](#recommended-airports)

---

## Subscription Converter Tools

Most proxy services (called "airports") provide subscription URLs that deliver node lists in specific formats. Subscription converters transform these into Clash's native YAML configuration, enabling rule-based routing and automatic failover.

### Online Converters

| Tool | Features | Link | Best For |
|------|----------|------|----------|
| **ACL4SSR** | Most popular, extensive rule sets, frequent updates | [acl4ssr-sub.github.io](https://acl4ssr-sub.github.io) | General users |
| **肥羊转换 (Feeyang)** | Multiple output formats, custom rules support | [suburl.v1.mk](https://suburl.v1.mk) | Advanced users |
| **Sub-Web** | Open source, self-hostable, fully customizable UI | [sub.xeton.dev](https://sub.xeton.dev) | Privacy-conscious users |
| **subconverter API** | Programmatic conversion, scriptable | Direct API access | Developers |

### Self-Hosted Converter (Docker)

Running your own converter gives you full control over rules, filters, and data privacy — your subscription never leaves your own server.

```bash
# Deploy subconverter via Docker
docker run -d \
  --name subconverter \
  --restart=always \
  -p 25500:25500 \
  tindy2013/subconverter:latest

# Convert a subscription via API
# Clash format:
curl "http://localhost:25500/sub?target=clash&url=https://YOUR_SUBSCRIPTION_URL"

# V2Ray format:
curl "http://localhost:25500/sub?target=v2ray&url=https://YOUR_SUBSCRIPTION_URL"

# Surge format:
curl "http://localhost:25500/sub?target=surge&url=https://YOUR_SUBSCRIPTION_URL"
```

### Essential Converter Parameters

| Parameter | Value | Description |
|-----------|-------|-------------|
| `target` | `clash` / `v2ray` / `surge` / `quanx` | Output format |
| `url` | Your subscription URL (URL-encoded) | Source subscription |
| `insert` | `false` | Don't insert the original URL |
| `emoji` | `true` | Add emoji flags to node names |
| `sort` | `true` | Alphabetically sort nodes |
| `expand` | `true` | Expand all fields |
| `fdn` | `true` | Filter duplicate nodes |

---

## Platform Client Downloads

### Windows

| Client | Features | Download | Notes |
|--------|----------|----------|-------|
| **Clash Verge Rev** | Modern UI, TUN mode, profile sync | [GitHub](https://github.com/clash-verge-rev/clash-verge-rev/releases) | Recommended — most active development |
| **Clash for Windows (CFW)** | Mature, feature-rich, extensive docs | [clash-for-windows.net](https://clash-for-windows.net) | Classic choice |
| **v2rayN** | Multi-protocol, V2Ray core | [GitHub](https://github.com/2dust/v2rayN/releases) | Best for V2Ray/VLESS |

### macOS

| Client | Features | Download | Notes |
|--------|----------|----------|-------|
| **Clash Verge Rev** | Cross-platform, unified experience | [GitHub](https://github.com/clash-verge-rev/clash-verge-rev/releases) | Recommended for macOS |
| **ClashX Pro** | Native macOS, menu bar app | [GitHub](https://github.com/yichengchen/clashX-Pro/releases) | Simple and lightweight |
| **V2rayU** | V2Ray native, full protocol support | [GitHub](https://github.com/yanue/V2rayU/releases) | V2Ray users |

### Linux

| Client | Features | Install |
|--------|----------|---------|
| **Clash Verge Rev** | GUI for Linux, same as Windows/macOS | Flatpak / AppImage |
| **Clash for Windows (CFW)** | Works via Wine on Linux | Manual |
| **Clash Meta (CLI)** | Terminal-only, highly scriptable | `brew install clash-meta` / manual binary |

### Android

| Client | Features | Download | Notes |
|--------|----------|----------|-------|
| **Clash for Android (CfA)** | Full feature set, TUN mode | [GitHub](https://github.com/Kr328/ClashForAndroid/releases) | Recommended |
| **v2rayNG** | V2Ray/VLESS native, lightweight | [GitHub](https://github.com/2dust/v2rayNG/releases) | V2Ray primary |
| **SFA (SingBox for Android)** | Sing-box core, latest protocols | [GitHub](https://github.com/SagerNet/Sing-Box/releases) | Sing-box users |

### iOS

| Client | App Store Price | Notes |
|--------|----------------|-------|
| **Shadowrocket** | ¥18 | Most popular, universal protocol support |
| **Stash** | ¥18 | Clash native, excellent rule management |
| **Quantumult X** | ¥68 | Advanced users, sophisticated rule syntax |
| **Surge** | ¥328 | Professional-grade, developer features |

---

## Understanding the Clash Config File

A Clash configuration file (`.yaml`) controls how traffic is routed. Understanding its structure lets you debug issues and customize behavior.

### Full Config Structure Explained

```yaml
# =============================================
# PORT & NETWORK SETTINGS
# =============================================
mixed-port: 7890          # HTTP/SOCKS5 combined port (use this for most apps)
bind-address: "*"         # Listen on all interfaces
allow-lan: false           # Don't allow LAN access (set true for router use)
ipv6: false                # Disable IPv6 to avoid leaks

# =============================================
# LOGGING
# =============================================
log-level: info            # debug / info / warn / error
# Uncomment to write to file:
# external-controller: 0.0.0.0:9090
# external-ui: ui

# =============================================
# DNS CONFIGURATION (Critical for blocking & routing)
# =============================================
dns:
  enable: true
  ipv6: false
  enhanced-mode: fake-ip    # fake-ip: returns 198.18.x.x; redir-host: real DNS
  fake-ip-range: 198.18.0.1/16
  # When enhanced-mode is fake-ip, these servers answer all queries
  nameserver:
    - 223.5.5.5             # Aliyun DNS (China-optimized)
    - 119.29.29.29          # DNSPod (China-optimized)
  # Fallback servers used when nameserver fails
  fallback:
    - 8.8.8.8               # Google DNS
    - 1.1.1.1               # Cloudflare DNS
  # Fallback filter: use fallback only when nameserver is unavailable
  fallback-filter:
    geoip: true
    geoip-code: CN

# =============================================
# PROXY NODES
# =============================================
proxies:
  # Shadowsocks example
  - name: "Japan-Shadowsocks"
    type: ss
    server: jp.example.com
    port: 443
    cipher: aes-256-gcm
    password: "your-password-here"
    plugin: v2ray-plugin
    plugin-opts:
      mode: websocket          # WebSocket transport for censorship evasion
      host: jp.example.com
      path: "/v2ray"
      tls: true

  # VLESS + TLS example (recommended modern protocol)
  - name: "HK-VLESS"
    type: vless
    server: hk.example.com
    port: 443
    uuid: "your-uuid-here"
    flow: "xtls-rprx-vision"  # or "tls" for TLS (not XTLS)
    network: tcp
    tls: true
    sni: hk.example.com
    alpn:
      - h2
      - http/1.1

  # Trojan example
  - name: "SG-Trojan"
    type: trojan
    server: sg.example.com
    port: 443
    password: "your-trojan-password"
    sni: sg.example.com
    alpn:
      - h2
      - http/1.1
    udp: true

# =============================================
# PROXY GROUPS
# =============================================
proxy-groups:
  # Auto-select: automatically picks the fastest available node
  - name: "🚀 Auto-Select"
    type: url-test
    proxies:
      - Japan-Shadowsocks
      - HK-VLESS
      - SG-Trojan
    url: "http://www.gstatic.com/generate_204"
    interval: 300            # Test every 5 minutes
    tolerance: 50             # Switch if latency difference > 50ms
    lazy: true               # Only test when a node is needed

  # Manual select group
  - name: "✈️ Manual"
    type: select
    proxies:
      - Japan-Shadowsocks
      - HK-VLESS
      - SG-Trojan
      - DIRECT

  # URL test group for specific region
  - name: "🇺🇸 US-Select"
    type: url-test
    filter: "US"             # Only test nodes with "US" in name
    url: "http://www.gstatic.com/generate_204"
    interval: 300

  # Load balance across multiple nodes
  - name: "⚖️ Load-Balance"
    type: load-balance
    proxies:
      - Japan-Shadowsocks
      - HK-VLESS
    strategy: consistent-hashing   # or: round-robin
```

---

## Rule-Provider System

Rule-providers load rules dynamically from remote URLs, keeping your config lightweight while providing access to thousands of community-maintained rules.

```yaml
rule-providers:
  # Block ads and trackers at the network level
  reject:
    type: http
    behavior: domain
    url: "https://cdn.jsdelivr.net/gh/Loyalsoldier/clash-rules@release/reject.txt"
    path: ./ruleset/reject.yaml
    interval: 86400           # Update every 24 hours

  # Domain-based proxy rules
  proxy-domains:
    type: http
    behavior: domain
    url: "https://cdn.jsdelivr.net/gh/Loyalsoldier/clash-rules@release/proxy.txt"
    path: ./ruleset/proxy-domains.yaml
    interval: 86400

  # Domain-based direct rules (CN sites)
  direct-domains:
    type: http
    behavior: domain
    url: "https://cdn.jsdelivr.net/gh/Loyalsoldier/clash-rules@release/direct.txt"
    path: ./ruleset/direct-domains.yaml
    interval: 86400

  # IP-based rules for GEO blocking
  geoip-cn:
    type: http
    behavior: ipcidr
    url: "https://cdn.jsdelivr.net/gh/Loyalsoldier/clash-rules@release/gfw.txt"
    path: ./ruleset/geoip-cn.yaml
    interval: 86400
```

### Rule Types Reference

| Rule Type | Example | Use Case |
|-----------|---------|----------|
| `DOMAIN` | `DOMAIN,google.com` | Exact domain match |
| `DOMAIN-SUFFIX` | `DOMAIN-SUFFIX,google.com` | All subdomains of google.com |
| `DOMAIN-KEYWORD` | `DOMAIN-KEYWORD,google` | Any domain containing "google" |
| `GEOIP` | `GEOIP,CN,DIRECT` | All IPs registered in China → direct |
| `IP-CIDR` | `IP-CIDR,10.0.0.0/8,DIRECT` | Private IP ranges → direct |
| `RULE-SET` | `RULE-SET,reject,REJECT` | Use rule-provider set |
| `MATCH` | `MATCH,Proxy` | Everything else → default group |

---

## Proxy Group Strategies

### Recommended Proxy Group Setup

```yaml
proxy-groups:
  # Primary: auto-select the fastest node
  - name: "🌐 Proxy"
    type: url-test
    proxies:
      - Japan-Shadowsocks
      - HK-VLESS
      - SG-Trojan
    url: "http://www.gstatic.com/generate_204"
    interval: 300
    tolerance: 50
    lazy: true

  # Fallback: use if auto-select fails
  - name: "⏭️ Fallback"
    type: fallback
    proxies:
      - SG-Trojan
      - Japan-Shadowsocks
      - HK-VLESS
    url: "http://www.gstatic.com/generate_204"
    interval: 300

  # Manual override
  - name: "🔧 Manual"
    type: select
    proxies:
      - 🌐 Proxy
      - ⏭️ Fallback
      - DIRECT
```

### Rule Ordering (Important!)

Rules are evaluated **top to bottom**. Place more specific rules before general ones:

```
1. RULE-SET, reject           # Block ads first
2. DOMAIN-SUFFIX,baidu.com   # Direct specific domains
3. RULE-SET,direct            # Direct all CN sites
4. GEOIP,CN,DIRECT            # Direct all Chinese IPs
5. RULE-SET,proxy             # Proxy foreign domains
6. MATCH,🌐 Proxy             # Everything else → auto-select
```

---

## Advanced Topics

### TUN Mode (System-Wide Proxy)

TUN mode intercepts all system traffic at the kernel level, meaning apps that don't support proxy settings still route through Clash.

**Clash Verge Rev:**
Settings → TUN Mode → Enable → Save

**Clash for Windows:**
General → Service Mode → Install → Enable TUN Mode

**Clash for Android:**
Settings → TUN Mode → Enable

### DNS over HTTPS (DoH / DoQ)

Replace plaintext DNS with encrypted DNS to prevent DNS-based blocking and snooping:

```yaml
dns:
  enable: true
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16
  nameserver:
    - https://doh.qq.com/dns-query      # Tencent DoH
    - https://doh.alidns.com/format/json # Aliyun DoH
  fallback:
    - https://1.1.1.1/dns-query          # Cloudflare DoH
    - https://dns.google/dns-query       # Google DoH
  fallback-filter:
    geoip: true
    geoip-code: CN
```

### Segment Routing (分流策略)

Route specific apps, domains, or IP ranges through different proxy groups:

```yaml
proxy-groups:
  - name: "🎬 Streaming"
    type: select
    proxies:
      - HK-VLESS          # Hong Kong nodes optimized for streaming
      - DIRECT

  - name: "💼 Work"
    type: select
    proxies:
      - SG-Trojan         # Singapore for low latency
      - JP-Shadowsocks
```

```yaml
# In your rules section:
# Netflix goes to streaming group
- DOMAIN-SUFFIX,netflix.com,🎬 Streaming
- DOMAIN-SUFFIX,nflxvideo.net,🎬 Streaming

# Work domains go to work group
- DOMAIN-KEYWORD,slack,💼 Work
- DOMAIN-SUFFIX,notion.so,💼 Work
```

---

## Troubleshooting

### Problem: Subscription Conversion Fails

| Cause | Solution |
|-------|----------|
| Subscription URL expired | Contact your airport support or renew |
| URL not URL-encoded | Encode special characters: `?` → `%3F`, `&` → `%26` |
| Format not supported | Try a different converter (ACL4SSR vs Feeyang) |
| Network blocked | Access via proxy or use self-hosted converter |

### Problem: Node Connects But No Traffic

| Cause | Solution |
|-------|----------|
| DNS leak | Enable `enhanced-mode: fake-ip` and configure DNS properly |
| TLS certificate mismatch | Check `sni` field matches server hostname |
| Protocol mismatch | Verify node type (ss/vless/trojan) matches server config |
| Firewall blocking | Allow the port in your local firewall |

### Problem: Speed is Very Slow

- Run latency tests in your client to find faster nodes
- Enable URL-test auto-select with lower tolerance
- Try switching from `redir-host` to `fake-ip` DNS mode
- Check if your ISP is throttling proxy protocols (try different ports)
- Switch from TCP to WebSocket + TLS transport

---

## Recommended Airports

| Airport | Key Features | Starting Price | Link |
|---------|-------------|--------------|------|
| **ClashVIP** | High-speed dedicated lines, global nodes, excellent uptime | ¥15/mo | [clashvip.net](https://clashvip.net) |
| **ClashHub** | Optimized routes, strong CN routing, responsive support | ¥20/mo | [clashhub.net](https://clashhub.net) |
| **机场导航** | Multi-airport comparison, pricing matrix, node maps | Free | [nav.clashvip.net](https://nav.clashvip.net) |

---

## License

MIT License - 2026

<p align="center">
  <a href="https://clashvip.net">ClashVIP</a> |
  <a href="https://clashhub.net">ClashHub</a> |
  <a href="https://clash-for-windows.net">CFW Official</a>
</p>

---

> For more VPS & Clash tools, check out [Awesome VPS & Clash Tools](https://github.com/CG-spring/awesome-vps-clash-tools) — the complete curated collection.
