<html>
<body>
<!--StartFragment--><h2 data-start="289" data-end="334">🧭 欢迎访问 Levi 的 Custom_OpenClash_Rules Wiki</h2>
<p data-start="336" data-end="415">这是一个在原项目基础上扩展的 OpenClash 配置方案，<br data-start="366" data-end="369">
专为 <strong data-start="372" data-end="389">SmartDNS 深度整合</strong> 与 <strong data-start="392" data-end="408">BT/PT 下载兼容优化</strong> 而设计。</p>
<p data-start="417" data-end="486">本项目旨在让 OpenClash 运行更加高效、稳定、智能，<br data-start="447" data-end="450">
同时兼顾国内外 DNS 分流、追踪器（Tracker）可用性与隐私保护。</p>
<hr data-start="488" data-end="491">
<h2 data-start="493" data-end="503">⚙️ 主要特色</h2>
<h3 data-start="505" data-end="528">🧩 1. SmartDNS 深度整合</h3>
<ul data-start="529" data-end="678">
<li data-start="529" data-end="569">
<p data-start="531" data-end="569">SmartDNS 与 OpenClash 协同工作，精确控制域名解析路径</p>
</li>
<li data-start="570" data-end="601">
<p data-start="572" data-end="601">实现 CN / Non-CN 域名分组、测速、缓存策略</p>
</li>
<li data-start="602" data-end="638">
<p data-start="604" data-end="638">支持 DoH / DoT / DoQ / DoH3 协议混合上游</p>
</li>
<li data-start="639" data-end="678">
<p data-start="641" data-end="678">可选择“最快 IP”、“最快响应”模式，自定义 fallback 策略</p>
</li>
</ul>
<h3 data-start="680" data-end="708">🌀 2. BT/PT Tracker 兼容增强</h3>
<ul data-start="709" data-end="888">
<li data-start="709" data-end="765">
<p data-start="711" data-end="765">优化 Tracker 域名匹配规则（<code data-start="729" data-end="762">GeoSite:category-public-tracker</code>）</p>
</li>
<li data-start="766" data-end="800">
<p data-start="768" data-end="800">提供直连优先策略，确保 DHT/Tracker 不受代理干扰</p>
</li>
<li data-start="801" data-end="844">
<p data-start="803" data-end="844">兼容主流客户端（qBittorrent、Transmission、aria2）</p>
</li>
<li data-start="845" data-end="888">
<p data-start="847" data-end="888">可选 Fake-IP Filter 模式，防止局域网 Tracker 错误解析</p>
</li>
</ul>
<h3 data-start="890" data-end="907">🧠 3. 自定义规则体系</h3>
<ul data-start="908" data-end="1007">
<li data-start="908" data-end="951">
<p data-start="910" data-end="951">GEOIP / GEOSITE / DOMAIN-KEYWORD 三层匹配逻辑</p>
</li>
<li data-start="952" data-end="970">
<p data-start="954" data-end="970">自动同步上游规则仓库（可选）</p>
</li>
<li data-start="971" data-end="1007">
<p data-start="973" data-end="1007">支持独立分组规则导入（如 BT、Game、Media、AI 等）</p>
</li>
</ul>
<h3 data-start="1009" data-end="1024">🧰 4. 适配与环境</h3>
<ul data-start="1025" data-end="1144">
<li data-start="1025" data-end="1063">
<p data-start="1027" data-end="1063">适配 iStoreOS 24.10.x、OpenWrt 23.05+</p>
</li>
<li data-start="1064" data-end="1098">
<p data-start="1066" data-end="1098">完全兼容 Docker 环境、x86_64 平台与多网口架构</p>
</li>
<li data-start="1099" data-end="1144">
<p data-start="1101" data-end="1144">可配合 SmartDNS 插件 UI、OpenClash Dashboard 使用</p>
</li>
</ul>
<hr data-start="1146" data-end="1149">
<h2 data-start="1151" data-end="1161">📘 教程索引</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
章节 | 内容简介
-- | --
OpenClash 设置方案 | 基础配置与最佳实践
SmartDNS 优化指南 | CN/Non-CN 分流、测速、DoH 组策略
BT/PT 兼容方案 | Tracker、Fake-IP Filter、直连优化
IPv6 设置方案 | IPv6 优雅启用与前缀委托配置
故障排除 | 常见问题与性能调优
附录：规则同步与维护 | 自动同步上游、仓库更新策略

</div></div>
<hr data-start="1485" data-end="1488">
<h2 data-start="1490" data-end="1500">💡 项目说明</h2>
<ul data-start="1502" data-end="1612">
<li data-start="1502" data-end="1535">
<p data-start="1504" data-end="1535">本仓库基于 Aethersailor 原版规则仓库二次开发</p>
</li>
<li data-start="1536" data-end="1558">
<p data-start="1538" data-end="1558">去除部分弃用功能（如无插件广告拦截）改用smartDNS拦截广告</p>
</li>
<li data-start="1559" data-end="1589">
<p data-start="1561" data-end="1589">增加 SmartDNS 与 Tracker 兼容特性</p>
</li>
<li data-start="1590" data-end="1612">
<p data-start="1592" data-end="1612">所有配置与示例均基于实际使用环境验证</p>
</li>
</ul>
<hr data-start="1614" data-end="1617">
<h2 data-start="1619" data-end="1627">🪶 致谢</h2>
<ul data-start="1629" data-end="1748">
<li data-start="1629" data-end="1693">
<p data-start="1631" data-end="1693">原作者 <a data-start="1635" data-end="1682" class="decorated-link" rel="noopener" target="_new" href="https://github.com/Aethersailor">Aethersailor<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a> 提供基础规则框架</p>
</li>
<li data-start="1694" data-end="1728">
<p data-start="1696" data-end="1728">OpenClash / SmartDNS 官方团队的长期支持</p>
</li>
<li data-start="1729" data-end="1748">
<p data-start="1731" data-end="1748">所有参与测试、优化与反馈的用户</p>
</li>
</ul>
<hr data-start="1750" data-end="1753">
<h2 data-start="1755" data-end="1766">🛰️ 仓库信息</h2>
<p data-start="1768" data-end="2010"><strong data-start="1768" data-end="1777">仓库地址：</strong> <a data-start="1778" data-end="1904" class="decorated-link" rel="noopener" target="_new" href="https://github.com/levi882/Custom_OpenClash_Rules_SmartDNS_PT">https://github.com/levi882/Custom_OpenClash_Rules_SmartDNS_PT<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a><br data-start="1904" data-end="1907">
<strong data-start="1907" data-end="1916">同步上游：</strong> <a data-start="1917" data-end="2010" class="decorated-link" rel="noopener" target="_new" href="https://github.com/Aethersailor/Custom_OpenClash_Rules">Aethersailor/Custom_OpenClash_Rules</a></p><!--EndFragment-->
</body>
</html>🧭 欢迎访问 Levi 的 Custom_OpenClash_Rules Wiki

这是一个在原项目基础上扩展的 OpenClash 配置方案，
专为 SmartDNS 深度整合 与 BT/PT 下载兼容优化 而设计。

本项目旨在让 OpenClash 运行更加高效、稳定、智能，
同时兼顾国内外 DNS 分流、追踪器（Tracker）可用性与隐私保护。

⚙️ 主要特色
🧩 1. SmartDNS 深度整合

SmartDNS 与 OpenClash 协同工作，精确控制域名解析路径

实现 CN / Non-CN 域名分组、测速、缓存策略

支持 DoH / DoT / DoQ / DoH3 协议混合上游

可选择“最快 IP”、“最快响应”模式，自定义 fallback 策略

🌀 2. BT/PT Tracker 兼容增强

优化 Tracker 域名匹配规则（GeoSite:category-public-tracker）

提供直连优先策略，确保 DHT/Tracker 不受代理干扰

兼容主流客户端（qBittorrent、Transmission、aria2）

Fake-IP Filter 模式，防止局域网 Tracker 错误解析

🧠 3. 自定义规则体系

GEOIP / GEOSITE / DOMAIN-KEYWORD 三层匹配逻辑

自动同步上游规则仓库（可选）

支持独立分组规则导入（如 BT、Game、Media、AI 等）

🧰 4. 适配与环境

适配 iStoreOS 24.10.x、OpenWrt 23.05+

完全兼容 Docker 环境、x86_64 平台与多网口架构

可配合 SmartDNS 插件 UI、OpenClash Dashboard 使用

📘 教程索引
章节	内容简介
OpenClash 设置方案
	基础配置与最佳实践
SmartDNS 优化指南
	CN/Non-CN 分流、测速、DoH 组策略
BT/PT 兼容方案
	Tracker、Fake-IP Filter、直连优化
IPv6 设置方案
	IPv6 优雅启用与前缀委托配置
故障排除
	常见问题与性能调优
附录：规则同步与维护
	自动同步上游、仓库更新策略
💡 项目说明

本仓库基于 Aethersailor 原版规则仓库二次开发

去除部分弃用功能（如无插件广告拦截）

增加 SmartDNS 与 Tracker 兼容特性

所有配置与示例均基于实际使用环境验证

🪶 致谢

原作者 [Aethersailor](https://github.com/Aethersailor)
 提供基础规则框架

OpenClash / SmartDNS 官方团队的长期支持

所有参与测试、优化与反馈的用户

🛰️ 仓库信息

仓库地址： https://github.com/levi882/Custom_OpenClash_Rules_SmartDNS_PT

同步上游： [Aethersailor/Custom_OpenClash_Rules](https://github.com/Aethersailor/Custom_OpenClash_Rules)