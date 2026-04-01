# Clash 订阅转换与客户端配置指南

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/CG-spring/clash-subscription-tools.svg?style=flat-square)](https://github.com/CG-spring/clash-subscription-tools/stargazers)

> Clash 订阅转换与客户端配置完全指南 - 订阅转换、规则配置、客户端下载、使用教程
> 
> 支持 Clash/V2Ray/Trojan/Shadowsocks 全平台客户端

**中文** | **[English](README_EN.md)**

---

## 目录

- [订阅转换工具](#订阅转换工具)
- [主流客户端下载](#主流客户端下载)
- [Clash 配置详解](#clash-配置详解)
- [分流规则设置](#分流规则设置)
- [常见问题](#常见问题)

---

## 订阅转换工具

### 在线转换

| 工具 | 特点 | 链接 |
|------|------|------|
| **ACL4SSR** | 最流行，规则丰富 | [在线转换](https://acl4ssr-sub.github.io) |
| **肥羊转换** | 支持多种格式 | [在线转换](https://suburl.v1.mk) |
| **Sub-Web** | 开源自建 | [在线转换](https://sub.xeton.dev) |

### 本地转换工具

```bash
# subconverter Docker 部署
docker run -d --name subconverter --restart=always -p 25500:25500 tindy2013/subconverter

# 访问
http://localhost:25500/sub?target=clash&url=<订阅链接>
```

### 转换参数说明

| 参数 | 说明 |
|------|------|
| `target=clash` | 转换为 Clash 配置 |
| `target=v2ray` | 转换为 V2Ray 配置 |
| `target=surge` | 转换为 Surge 配置 |

---

## 主流客户端下载

### Windows

| 客户端 | 特点 | 下载 |
|--------|------|------|
| **Clash Verge Rev** | 推荐，界面美观 | [GitHub](https://github.com/clash-verge-rev/clash-verge-rev/releases) |
| **Clash for Windows** | 经典客户端 | [官网](https://clash-for-windows.net) |
| **v2rayN** | 多协议支持 | [GitHub](https://github.com/2dust/v2rayN/releases) |

### macOS

| 客户端 | 特点 | 下载 |
|--------|------|------|
| **Clash Verge Rev** | 跨平台推荐 | [GitHub](https://github.com/clash-verge-rev/clash-verge-rev/releases) |
| **ClashX Pro** | 原生 macOS | [GitHub](https://github.com/yichengchen/clashX/releases) |
| **V2rayU** | 多协议 | [GitHub](https://github.com/yanue/V2rayU/releases) |

### Android

| 客户端 | 特点 | 下载 |
|--------|------|------|
| **Clash for Android** | 推荐 | [GitHub](https://github.com/Kr328/ClashForAndroid/releases) |
| **v2rayNG** | 多协议 | [Google Play](https://play.google.com/store/apps/details?id=com.v2ray.ang) |

### iOS

| 客户端 | 特点 | 价格 |
|--------|------|------|
| **Shadowrocket** | 推荐，功能全 | ¥18 |
| **Stash** | Clash 原生 | ¥18 |
| **Quantumult X** | 高级功能 | ¥68 |

---

## Clash 配置详解

### 基础配置结构

```yaml
# 基础设置
mixed-port: 7890          # HTTP/SOCKS5 混合端口
allow-lan: false          # 不允许局域网访问
bind-address: '*'         # 绑定地址
mode: rule                # 规则模式
log-level: info           # 日志级别
ipv6: false               # 关闭 IPv6

# DNS 设置
dns:
  enable: true
  ipv6: false
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16
  nameserver:
    - 223.5.5.5
    - 119.29.29.29
  fallback:
    - 8.8.8.8
    - 1.1.1.1

# 代理节点
proxies:
  - name: "节点1"
    type: ss
    server: server.com
    port: 443
    cipher: aes-256-gcm
    password: "password"

# 代理组
proxy-groups:
  - name: "Proxy"
    type: select
    proxies:
      - 节点1
      - DIRECT

# 规则
rules:
  - DOMAIN-SUFFIX,google.com,Proxy
  - GEOIP,CN,DIRECT
  - MATCH,Proxy
```

---

## 分流规则设置

### 常用规则集

```yaml
rule-providers:
  reject:
    type: http
    behavior: domain
    url: "https://cdn.jsdelivr.net/gh/Loyalsoldier/clash-rules@release/reject.txt"
    path: ./ruleset/reject.yaml
    interval: 86400

  proxy:
    type: http
    behavior: domain
    url: "https://cdn.jsdelivr.net/gh/Loyalsoldier/clash-rules@release/proxy.txt"
    path: ./ruleset/proxy.yaml
    interval: 86400

  direct:
    type: http
    behavior: domain
    url: "https://cdn.jsdelivr.net/gh/Loyalsoldier/clash-rules@release/direct.txt"
    path: ./ruleset/direct.yaml
    interval: 86400
```

### 分流规则示例

```yaml
rules:
  # 广告拦截
  - RULE-SET,reject,REJECT
  
  # 代理域名
  - RULE-SET,proxy,Proxy
  
  # 直连域名
  - RULE-SET,direct,DIRECT
  
  # 国内 IP 直连
  - GEOIP,CN,DIRECT
  
  # 其他走代理
  - MATCH,Proxy
```

---

## 常见问题

### Q1: 订阅转换失败？

| 原因 | 解决方法 |
|------|----------|
| 订阅链接失效 | 联系机场客服 |
| 格式不兼容 | 尝试其他转换工具 |
| 网络问题 | 检查网络连接 |

### Q2: 节点无法连接？

| 检查项 | 操作 |
|--------|------|
| 订阅是否过期 | 续费订阅 |
| 端口被封锁 | 切换节点 |
| 时间不同步 | 同步系统时间 |

### Q3: 如何开启 TUN 模式？

```
Clash Verge: 设置 → TUN 模式 → 开启
Clash for Windows: General → Service Mode → Install → TUN Mode
```

---

## 推荐机场

| 机场 | 特点 | 价格 | 链接 |
|------|------|------|------|
| **ClashVIP** | 高性价比 | ¥15/月起 | [官网](https://clashvip.net) |
| **ClashHub** | 专线优化 | ¥20/月起 | [官网](https://clashhub.net) |
| **机场导航** | 多机场对比 | 免费 | [导航](https://nav.clashvip.net) |

---

## License

MIT License - 2026

<p align="center">
  <a href="https://clashvip.net">ClashVIP</a> |
  <a href="https://clashhub.net">ClashHub</a> |
  <a href="https://clash-for-windows.net">CFW官网</a>
</p>

---

> 更多 VPS & Clash 工具，请查看 [Awesome VPS & Clash Tools](https://github.com/CG-spring/awesome-vps-clash-tools) 精选合集
