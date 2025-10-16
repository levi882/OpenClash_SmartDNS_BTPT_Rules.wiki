
<img width="1373" height="2015" alt="PixPin_2025-10-16_12-15-35" src="https://github.com/user-attachments/assets/d1804c6c-6236-441c-bac8-367294d19288" />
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



