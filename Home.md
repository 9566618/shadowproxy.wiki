# OpenWRT透明网关配置

# 2025-07-26
从`OpenVPN`转为`Wireguard`，相比较之下，wireguard更稳定，且没有重连问题，OpenVPN在iphone上的客户端会反复断开重连。

更新于2024-12-15 
* 目前v0.0.5版本已经稳定，解决了部分dns解析错误，做了一些优化，基本上的优化已经合并在shadowsocks-rust官方repo中，如果对本Repo中的binary文件存有安全疑虑的同学可以使用官方文件编译即可，注意编译时添加需要的feature。

## 本Wiki仅用于介绍个人透明网关配置，主路由模式，根据域名分流，稳定运行。

个人配置：光猫修改成桥接模式，后接OpenWRT软路由设备，由OpenWRT PPoPE拨号获取真实IPv4，而后在OpenWRT上安装Shadowproxy，OpenVPN Server，后接交换机，连接所有设备网线。即使在户外，当OpenVPN客户端连接到OpenWRT时，能自动通过OpenWRT设备上的透明代理服务实现网络自由访问（非常适合帮助什么都不懂的家里人，保持一致的三观）。

![image](https://github.com/user-attachments/assets/084473df-e2ec-4133-936b-d5c9d2f92c86)

* 上图为DNS解析流程图，为保持OpenWRT DNS服务稳定，设置DNSmasq转发模式，这样能够保留OpenWRT本身的DNS解析基础服务。Shadowsocks此处使用local-dns服务，根据ACL名单解析域名，此处在列表内均为需要代理解析的境外域名，即默认走国内DNS解析服务，以保证基础服务稳定。

![image](https://github.com/user-attachments/assets/7862ce5c-da45-4c2c-8507-6a0aa5ac187d)

* 上图为带有正确IP地址的数据包转发流程图。经过前面DNS解析，域名已经转换为真实的IP地址，注意数据包经过两次分流，第一次依赖本地nftable，利用防火墙mangle机制实现分流，属于国内ip地址则直接由路由获取数据。若为境外IP，则转发给Shadowsocks的local-redir透明代理，此处基于tproxy实现转发，默认情况下，redir会转发所有接收到的IP数据包，但若在内部IP集合分流的名单中时，不走代理。经过两次正反分流操作，实现IP的自由代理控制。