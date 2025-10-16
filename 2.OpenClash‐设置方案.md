# ⚙️ OpenClash 设置方案

本章节讲解如何配置 OpenClash，使其与 SmartDNS 协同工作，实现高性能分流与连接稳定性，附带原教程不再使用的去广告。
讨论的是主路由拨号环境运行openclash+smartDNS。

1.openclash页面设置如下：
<img width="1512" height="480" alt="PixPin_2025-10-16_11-07-39" src="https://github.com/user-attachments/assets/4ea11de9-8fe1-469f-a692-6e669a0167e1" />

个人使用的是istoreos,需要使用docker跑PT，因此开启TUN模式，协议栈使用system,性能最快，使用其他带docker的固件也需要开启TUN模式，

<img width="1444" height="1704" alt="PixPin_2025-10-16_11-07-55" src="https://github.com/user-attachments/assets/744ee9c6-dba2-44d1-95c9-2e70eae9345a" />

这么设置，绕过国内，性能最好，使用Google Play商店，需要单独再添加clientservices.googleapis.com这一条规则。

<img width="1488" height="313" alt="PixPin_2025-10-16_11-10-17" src="https://github.com/user-attachments/assets/b977ee77-35a9-4841-a328-e3c06d5f00a9" />

使用Dnsmasq转发，点一下清理缓存，如果要局域网设备访问控制，改成防火墙转发。

<img width="1503" height="289" alt="PixPin_2025-10-16_11-10-25" src="https://github.com/user-attachments/assets/e6ed1acf-ca56-4b49-9662-1017b74e2b38" />

机场不支持ipv6的话这么设置

<img width="1519" height="1357" alt="PixPin_2025-10-16_11-10-40" src="https://github.com/user-attachments/assets/63bb7c0c-33bc-499e-b5e7-3bf6983ca92d" />
<img width="1514" height="575" alt="PixPin_2025-10-16_11-10-45" src="https://github.com/user-attachments/assets/65ce4aca-b5b6-424d-abaf-fc7ff8840115" />

设定每天定时更新数据库，防止有的国内域名/ip未绕过内核

<img width="1558" height="849" alt="PixPin_2025-10-16_11-10-58" src="https://github.com/user-attachments/assets/982ee264-da4f-47ff-8612-0335a1c2c9ce" />

选择Develop分支，选择自己的架构的内核

<img width="1154" height="1576" alt="PixPin_2025-10-16_11-11-24" src="https://github.com/user-attachments/assets/3fbacdc2-f4cd-4747-8617-d193f4447042" />

大多数保持不变，可以修改测速的灵敏度

<img width="1127" height="1251" alt="PixPin_2025-10-16_11-11-37" src="https://github.com/user-attachments/assets/58b51833-ba7d-4b5b-8b00-0fb4367f14a3" />

这么设置，仅使用smartdns上游的dns服务器。

<img width="823" height="429" alt="PixPin_2025-10-16_11-26-00" src="https://github.com/user-attachments/assets/82032a3b-adaf-47f9-a846-42e2c3a08984" />

添加需要fakeip过滤的域名

<img width="1102" height="1143" alt="PixPin_2025-10-16_11-12-00" src="https://github.com/user-attachments/assets/854c124f-61fa-47c2-8bca-9d1597246860" />

保险起见，启用进程规则，让本地跑的容器进程也走直连。其余按图里这么设置。

<img width="1107" height="1144" alt="PixPin_2025-10-16_11-12-08" src="https://github.com/user-attachments/assets/57639fa7-17cf-469b-ac24-8018583fa507" />

这个smart可开可不开，要自己训练节点切换稳健性的话可以开

<img width="1049" height="498" alt="PixPin_2025-10-16_11-12-16" src="https://github.com/user-attachments/assets/19f22efa-c666-4937-a725-e3e6664fddb7" />

开启仅代理命中规则流量，自定义规则里面，使用qb容器的话加入- PROCESS-NAME,qbittorrent-nox,DIRECT，还有自己的ddns域名，tracker服务器地址，都加入到里面去使用Direct直连

<img width="1589" height="660" alt="PixPin_2025-10-16_11-35-34" src="https://github.com/user-attachments/assets/67ec9920-1832-4e91-b7fe-2ba315d7e3ae" />

确保只有这一个服务组，127.0.0.1:6053

<img width="1609" height="728" alt="PixPin_2025-10-16_11-35-40" src="https://github.com/user-attachments/assets/98311b42-7f83-41e3-87dd-c892d49c2804" />

不要勾选任何一个服务器

<img width="1598" height="668" alt="PixPin_2025-10-16_11-12-43" src="https://github.com/user-attachments/assets/997aa786-a06d-44da-9193-5224f438876a" />

设置订阅自动更新

<img width="1579" height="455" alt="PixPin_2025-10-16_11-12-53" src="https://github.com/user-attachments/assets/26e2ac2c-073d-43cc-a931-7dfe0b6aaee7" />

“配置管理”里面，确保规则集只有订阅里面下发的这几条，有很多的需要点下面的删除，然后重新订阅。

openclash的设置基本就到这里，下面来设置smartDNS。