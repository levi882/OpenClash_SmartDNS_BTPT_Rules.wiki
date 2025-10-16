# 🧩 SmartDNS 设置方案

本章节讲解 SmartDNS 设置方案。

首先去仓库下载安装包[https://github.com/pymumu/smartdns/releases/tag/Release47](https://github.com/pymumu/smartdns/releases/tag/Release47)      
固件软件源自带的版本太老了。

<img width="501" height="139" alt="PixPin_2025-10-16_11-45-49" src="https://github.com/user-attachments/assets/fe65a1df-daac-4c44-a355-a66e0b8d9296" />

<img width="1207" height="1126" alt="PixPin_2025-10-16_11-46-06" src="https://github.com/user-attachments/assets/53294dae-18cf-4b1e-abbd-8961d7e3e488" />

需要一个luci的界面ipk，一个软件的ipk。

<img width="1136" height="726" alt="PixPin_2025-10-16_11-47-01" src="https://github.com/user-attachments/assets/145d5ab4-d701-4eb5-abda-88a8d13d73f4" />

安装好后这么设置。不要勾选自动设置Dnsmasq，方案的设置dns查询路径是：


[LAN 客户端] （例如：PC、手机）
     |
     | DNS 请求  UDP/TCP 53 
     v
[OpenClash DNS (listen 0.0.0.0:7874, fake-ip) ]
     |--(规则判断：fake-ip-filter / domain-rules / geosite 等)--> 若需返回 fake-ip（fake-ip-enhanced）
     |         返回 198.18.0.x（由 fake-ip-range 分配），随后主机发起 TCP/UDP 连接 -> 被 Clash 的 TUN/重定向 捕获并按路由转发
     |
     |--(向上游解析)--> nameserver: 127.0.0.1:6053 (SmartDNS)
                           |
                           | SmartDNS：检查 domain-rules / domain-set
                           |    -> 匹配到某个 domain-set（例如: domain-rule-list-cfg11524b）?
                           |         -> 若映射到 -nameserver CN 则向 CN 组的上游查询
                           |         -> 若映射到 -nameserver Fallback 则向 Fallback 组查询（注意 Fallback 上游被配置为 -proxy default-proxy）
                           |
                           | SmartDNS 向具体上游发起查询（udp/tcp/doh）
                           |    - CN 组上游: 202.103.44.150, 202.103.24.68, [240e:...] 等（标了 -group CN）
                           |    - Fallback 组上游: dns.google/dns.cloudflare/quad9/... （这些被标注 -proxy default-proxy）
                           |
                           v
                       [上游 DNS Servers / DOH / proxied DOH]
                           |
                           v
                       返回 IP -> SmartDNS 可能根据策略做 IP alias / blacklist-ip 过滤 / cache -> 返回给 OpenClash DNS
     |
     v
[OpenClash DNS] 根据返回 & fake-ip-policy 最终把解析结果返回给客户端
     |
     v
[客户端] 发起连接（如果是 fake-ip，例如 198.18.x.x，则连接会被路由器上的 TUN/REDIR 捕获，走 Clash 的代理或直连策略）


<img width="1592" height="821" alt="PixPin_2025-10-16_12-09-23" src="https://github.com/user-attachments/assets/1aafe62f-c8b5-4c14-9923-de0a21d91d25" />
<img width="736" height="622" alt="PixPin_2025-10-16_12-10-19" src="https://github.com/user-attachments/assets/0e21cb08-209e-4176-8b21-d072096d6503" />

参考图里面的设置，CN服务器组需要设置排除默认，防止DNS泄露

<img width="1005" height="1271" alt="PixPin_2025-10-16_12-11-30" src="https://github.com/user-attachments/assets/0b5f232b-9c8b-48de-a3ca-ac0903341e5f" />

国外DOH服务器需要这么设置，包含在默认组里面，需要使用代理连接，防止DNS泄露



