# 🧩 SmartDNS 设置方案

本章节讲解 SmartDNS 设置方案。

首先去仓库下载安装包[https://github.com/pymumu/smartdns/releases/tag/Release47](https://github.com/pymumu/smartdns/releases/tag/Release47)      
固件软件源自带的版本太老了。

<img width="501" height="139" alt="PixPin_2025-10-16_11-45-49" src="https://github.com/user-attachments/assets/fe65a1df-daac-4c44-a355-a66e0b8d9296" />

<img width="1207" height="1126" alt="PixPin_2025-10-16_11-46-06" src="https://github.com/user-attachments/assets/53294dae-18cf-4b1e-abbd-8961d7e3e488" />

需要一个luci的界面ipk，一个软件的ipk。

<img width="1136" height="726" alt="PixPin_2025-10-16_11-47-01" src="https://github.com/user-attachments/assets/145d5ab4-d701-4eb5-abda-88a8d13d73f4" />

安装好后这么设置。不要勾选自动设置Dnsmasq，方案的设置dns查询路径是：


<img width="944" height="619" alt="PixPin_2025-10-16_12-14-03" src="https://github.com/user-attachments/assets/31c80d0e-22b6-46d7-8041-9b40fcd03be2" />



<img width="1592" height="821" alt="PixPin_2025-10-16_12-09-23" src="https://github.com/user-attachments/assets/1aafe62f-c8b5-4c14-9923-de0a21d91d25" />
<img width="736" height="622" alt="PixPin_2025-10-16_12-10-19" src="https://github.com/user-attachments/assets/0e21cb08-209e-4176-8b21-d072096d6503" />

参考图里面的设置，CN服务器组需要设置排除默认，防止DNS泄露

<img width="1005" height="1271" alt="PixPin_2025-10-16_12-11-30" src="https://github.com/user-attachments/assets/0b5f232b-9c8b-48de-a3ca-ac0903341e5f" />

国外DOH服务器需要这么设置，包含在默认组里面，需要使用代理连接，防止DNS泄露


<img width="1368" height="726" alt="PixPin_2025-10-16_12-16-39" src="https://github.com/user-attachments/assets/baaa4974-bec4-46ea-9cfa-4722d3917db7" />
<img width="824" height="919" alt="PixPin_2025-10-16_12-16-47" src="https://github.com/user-attachments/assets/b714cb47-f44d-4fde-b172-87362b3e64d3" />
<img width="782" height="775" alt="PixPin_2025-10-16_12-16-55" src="https://github.com/user-attachments/assets/e06fb3a8-be81-4e43-9540-56b8c303e46d" />
<img width="748" height="653" alt="PixPin_2025-10-16_12-17-01" src="https://github.com/user-attachments/assets/ca7f981b-1435-40cb-bd29-2e1e91481d53" />

高级设置里面这么设置，缓存不用设置很大，实际缓存超过1w都很少见
个人使用，查询了7万次缓存还不超过7千，如下图

<img width="1804" height="879" alt="PixPin_2025-10-16_12-18-24" src="https://github.com/user-attachments/assets/6b227f3f-b19b-420f-ae0d-a292ee12fc44" />

后面的第二DNS服务器、DNS64服务器配置不用管保持默认。

<img width="878" height="770" alt="PixPin_2025-10-16_12-19-55" src="https://github.com/user-attachments/assets/63da7673-ff1d-49e2-8268-2de1cfc02d31" />
下载文件设置每天自动更新

<img width="1613" height="881" alt="PixPin_2025-10-16_12-21-57" src="https://github.com/user-attachments/assets/08176c7f-e7e7-452e-bfef-831ff79f41f4" />
这里添加如图里面的域名规则，都是需要CN组来分流的，和上游openclash里面的geosite，geositegame基本保持一致，地址如下：

https://anti-ad.net/anti-ad-for-smartdns.conf

https://adrules.top/smart-dns.conf

https://raw.githubusercontent.com/Loyalsoldier/v2ray-rules-dat/release/direct-list.txt

https://raw.githubusercontent.com/Loyalsoldier/v2ray-rules-dat/release/china-list.txt

https://raw.githubusercontent.com/Loyalsoldier/v2ray-rules-dat/release/apple-cn.txt

https://raw.githubusercontent.com/Loyalsoldier/v2ray-rules-dat/release/google-cn.txt

https://raw.githubusercontent.com/levi882/Custom_OpenClash_Rules/main/rule/Custom_Direct_smartdns.txt

https://raw.githubusercontent.com/levi882/Custom_OpenClash_Rules/main/rule/IPTVMainland_Domain_smartdns.txt

https://raw.githubusercontent.com/levi882/Custom_OpenClash_Rules/main/rule/Game_Download_CDN_smartdns.txt

https://raw.githubusercontent.com/levi882/Custom_OpenClash_Rules/main/rule/Steam_CDN_smartdns.txt

前俩个广告过滤类型选择smartdns配置文件（/etc/smartdns/conf.d），后面选择域名列表（/etc/smartdns/domain-set)

<img width="1593" height="753" alt="PixPin_2025-10-16_12-25-39" src="https://github.com/user-attachments/assets/86fa4eeb-4991-4312-8f0c-d63edf29251b" />
<img width="790" height="795" alt="PixPin_2025-10-16_12-26-20" src="https://github.com/user-attachments/assets/2183e43e-c3ef-4678-894c-b7cc36c6c80a" />

然后在域名规则列表里面选择应用规则到CN服务器组

广告过滤在设置-高级设置里面,如图所示添加设置：

<img width="825" height="197" alt="PixPin_2025-10-16_12-41-05" src="https://github.com/user-attachments/assets/f4e880c9-f614-4966-ac10-fb54938eee97" />

openclash覆写设置里面设定代理：

<img width="1098" height="230" alt="PixPin_2025-10-16_12-28-33" src="https://github.com/user-attachments/assets/29c7453d-fbe3-4bde-9afd-4ceda7c791f9" />

<img width="846" height="264" alt="PixPin_2025-10-16_12-27-14" src="https://github.com/user-attachments/assets/16f53f9b-59da-409f-96c7-043238ccd78b" />

代理这里填写openclash的socks5地址。

<img width="860" height="791" alt="PixPin_2025-10-16_12-29-44" src="https://github.com/user-attachments/assets/83b9acf7-1eab-4de6-8c3c-c2173936d55f" />

最后在这里填入如下内容：

plugin smartdns_ui.so
smartdns-ui.www-root /usr/share/smartdns/wwwroot
smartdns-ui.ip http://0.0.0.0:6080
data-dir /etc/smartdns/data

表示开启webui，登录地址是你的路由器ip+6080端口
账号admin
密码password

<img width="1676" height="921" alt="PixPin_2025-10-16_12-32-00" src="https://github.com/user-attachments/assets/1ab18807-2246-4501-b4a7-f71ee9169bd4" />
<img width="1425" height="398" alt="PixPin_2025-10-16_12-31-51" src="https://github.com/user-attachments/assets/12b44268-f193-43b9-ae39-7123de290de2" />
<img width="1744" height="698" alt="PixPin_2025-10-16_12-31-24" src="https://github.com/user-attachments/assets/8305c4f9-dd6a-409d-bd60-6ac1d4648309" />
<img width="1683" height="677" alt="PixPin_2025-10-16_12-31-43" src="https://github.com/user-attachments/assets/7f622476-0653-434a-9d0c-fb0049a73dff" />

设置完毕后即可看到详细的查询信息，以及具体的分流策略，比如有的域名走的是CN，有的没有表明走的是Fallback国外的DOH，同时客户端只有127.0.0.1 openclash的，表明DNS分流成功了。
再进入下面这俩个网址：

[https://ipleak.net/](https://ipleak.net/)
[https://browserleaks.com/dns](https://browserleaks.com/dns)

<img width="964" height="888" alt="PixPin_2025-10-16_12-36-27" src="https://github.com/user-attachments/assets/485b9ee7-7f1a-4f55-9b91-b76c44ba9ad7" />
<img width="1845" height="909" alt="PixPin_2025-10-16_12-36-46" src="https://github.com/user-attachments/assets/ac7f4d0b-5747-45f8-8895-da94427d6905" />

只看到你定义的国外fallback doh服务器，说明dns没有泄露问题。


