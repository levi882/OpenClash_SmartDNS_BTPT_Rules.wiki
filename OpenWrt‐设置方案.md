📡 OpenWrt 设置方案

本章节讲解如何在 OpenWrt / iStoreOS 上为本项目（OpenClash + SmartDNS + BT/PT 优化）进行系统级环境配置。  
确保系统网络、DNS 与代理插件协同工作，最大化性能与稳定性。

---

## 一、系统版本与环境推荐

| 项目 | 推荐版本 | 说明 |
|------|------------|------|
| 系统固件 | iStoreOS 24.10.x / OpenWrt 23.05+ | 支持内核 6.6+、系统服务更稳定 |
| CPU 架构 | x86_64 / amd64-v3 | 性能与兼容性最佳 |
| OpenClash | 0.46.042-beta+ | 支持 TUN、Fake-IP、规则分组等 |
| SmartDNS | v47+ | 支持 DoH/DoT/DoQ/DoH3、测速与缓存 |
| Docker | 24.0+ | 可部署 qBittorrent / subconverter / Speedtest 等服务 |

---

## 二、网络拓扑建议

推荐结构（主路由拨号）：


[光猫桥接] → [OpenWrt 主路由（LeviWrt）]
├── VLAN 10.1.1.0/24（LAN）
├── VLAN 172.18.0.0/16（Docker）
└── VLAN 198.18.0.0/16（Fake-IP）


- 主路由运行：
  - PPPoE 拨号（带 IPv6 前缀委托）
  - OpenClash（TUN 模式）
  - SmartDNS（本地 DNS 转发）
  - Docker 容器（qbittorrent、subconverter 等）

---

## 三、基础系统配置

### 1️⃣ 启用 IPv6 前缀委托

