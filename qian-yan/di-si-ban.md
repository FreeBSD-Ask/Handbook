# 第四版

当前版本的手册体现了工作组的累积努力，工作组一直在审查和更新手册中的所有内容。以下是自第四版手册以来的主要更新。

* 手册从 [Docbook](https://docbook.org/) 转换为 [Hugo](https://gohugo.io/) 和 [AsciiDoctor](https://asciidoctor.org/)。
* 创建了 [FreeBSD 文档门户](https://docs.FreeBSD.org)。
* 更新了[简介](../di-1-zhang-jian-jie/1.1.-gai-shu.md)一章，改进了 FreeBSD 历史并修正了小笔误。
* 更新了[安装 FreeBSD](../di-2-zhang-an-zhuang-freebsd/2.1.-gai-shu.md)一章：升级了概述，反映了安装程序的最新变化，刷新了图片，为图片添加了替代文本，并删除了对特定版本的引用。
* 按 [hier(7)](https://man.freebsd.org/cgi/man.cgi?query=hier&sektion=7&format=html) 更新了 [FreeBSD 基础](../di-3-zhang-freebsd-ji-chu/3.1.-gai-shu.md)一章的表格、命令输出和目录结构。
* 更新了[安装应用程序：软件包和 Ports](../di-4-zhang-an-zhuang-ying-yong-cheng-xu-ruan-jian-bao-he-ports/4.1.-gai-shu.md)一章，简化了软件包搜索，更新了软件示例（Nginx 取代 Apache），改进了 [pkg(8)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=8&format=html) 自举过程，并新增了配置和管理软件包的说明，包括锁定与解锁。
* 更新了 [X Window 系统](../di-5-zhang-x-window-xi-tong/5.1.-gai-shu.md)一章，以反映 FreeBSD 图形功能的现状，删除了对旧 Intel 驱动、旧配置和 compiz 的过时引用，并把桌面环境（如 KDE Plasma 和 GNOME）的说明移到桌面环境一章，因为这些环境现在除 X11 外也支持 Wayland。
* 新增了 [Wayland](../di-6-zhang-freebsd-zhong-wayland/6.1.-gai.shu.md)一章，介绍在 FreeBSD 下安装和配置 Wayland。
* 新建了[网络](../di-7-zhang-wang-luo/7.1.-gai-shu.md)一章，介绍有线和无线网络的基本配置，包括主机名、DNS 和故障排除。有线网络、无线网络和 IPv6 的相关小节移入本章并做了更新：改进了命令输出、使用了 `sysrc`、AsciiDoc 语法也更规范。
* 更新了[桌面环境](../di-8-zhang-zhuo-mian-huan-jing/8.1.-gai-shu.md)一章：升级了 KDE Plasma、GNOME、XFCE、MATE、Cinnamon 和 LXQT 的安装说明，扩充了浏览器选项，新增开发工具一节，并更新了办公生产力、文档查看器和财务部分。
* 重写了[多媒体](../di-9-zhang-duo-mei-ti/9.1.-gai-shu.md)一章：更新了声音部分，新增声音混音器、音频播放器和视频播放器的表格，加入自动切换耳机的指导，新增会议与在线会议一节，并修订了图像扫描仪部分。
* 改进了[Linux 二进制兼容层](../di-12-zhang-linux-er-jin-zhi-jian-rong-ceng/12.1.-gai-shu.md)一章，更新了用 debootstrap 设置 Debian/Ubuntu 基本系统的说明。
* 为准确起见，[配置、服务、日志与电源管理](../di-14-zhang-pei-zhi-fu-wu-ri-zhi-yu-dian-yuan-guan-li/14.1.-gai-shu.md)一章更名，并更新了服务管理、cron 与 periodic、syslog、电源管理和交换空间等部分。新增了配置文件条目，删除了过时的调整部分。
* 更新了[安全](../di-16-zhang-an-quan/16.1.-gai-shu.md)一章，改进了基于 IPSec 的 VPN、账户安全、密码哈希、sudo/doas 以及 OpenSSH/OpenSSL 的内容。新增了 IDS、安全等级、文件标志、Capsicum、NFSv4 ACL 和资源限制等小节。
* 更新了[jail 与容器](../di-17-zhang-jail-yu-rong-qi/17.1.-gai-shu.md)一章，加入了 jail 类型（厚 jail、瘦 jail、VNET 和 Linux jail）、宿主系统配置、网络选项、jail 配置文件、设置步骤、升级方法、资源限制以及各种 jail 管理器和容器方案的细节。
* 更新了[电子邮件](../di-32-zhang-dian-zi-you-jian/32.1.-gai-shu.md)一章，加入了 DMA 的信息、Sendmail 的升级内容、如何把 DMA 和 Sendmail 改为使用其他 MTA 的说明，删除了拨号和 Fetchmail 部分，并对全章重新组织。
* [参考书目](../fu-lu-b-shu-mu/b.1.-freebsd-xiang-guan-shu-ji.md)大幅更新。
