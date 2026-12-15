# 本书的组织结构

全书在逻辑上分为五个独立的部分。第一部分是*快速开始*，涵盖 FreeBSD 的安装和基本用法。期望读者按顺序阅读这些章节，也可以跳过涉及熟悉主题的章节。第二部分是*常见任务*，涵盖 FreeBSD 的一些常用功能。本部分及后续各部分都可以不按顺序阅读。每章都以简洁的概述开头，说明该章涉及的内容以及读者应该已经了解的知识。这样设计是为了让随手翻阅的读者能够找到感兴趣的章节。第三部分是*系统管理*，涉及管理主题。第四部分是*网络通信*，涉及网络和服务器主题。第五部分包含参考信息的附录。

* **[简介](../di-1-zhang-jian-jie/1.1.-gai-shu.md)**：向新用户介绍 FreeBSD，描述 FreeBSD 项目的历史、目标和开发模型。
* **[安装 FreeBSD](../di-2-zhang-an-zhuang-freebsd/2.1.-gai-shu.md)**：带领用户完成使用 bsdinstall 安装 FreeBSD 9.*x* 及更高版本的整个过程。
* **[FreeBSD 基础](../di-3-zhang-freebsd-ji-chu/3.1.-gai-shu.md)**：介绍 FreeBSD 操作系统的基本命令和功能。如果熟悉 Linux® 或其他 UNIX® 变体，本章大概可以跳过。
* **[安装应用程序：软件包和 Ports](../di-4-zhang-an-zhuang-ying-yong-cheng-xu-ruan-jian-bao-he-ports/4.1.-gai-shu.md)**：介绍如何使用 FreeBSD 创新的 Ports 和标准二进制软件包安装第三方软件。
* **[X Window 系统](../di-5-zhang-x-window-xi-tong/5.1.-gai-shu.md)**：总体介绍 X Window 系统，尤其是如何在 FreeBSD 上使用 X11，并介绍 KDE、GNOME 等常见桌面环境。
* **[Wayland](../di-6-zhang-freebsd-zhong-wayland/6.1.-gai.shu.md)**：总体介绍 Wayland 显示服务器，尤其是在 FreeBSD 上使用 Wayland，并介绍 Wayfire、Hikari、Sway 等常见混成器。
* **[桌面环境](../di-8-zhang-zhuo-mian-huan-jing/8.1.-gai-shu.md)**：列出一些常见的桌面应用程序，如网页浏览器和办公套件，并说明如何在 FreeBSD 上安装它们。
* **[多媒体](../di-9-zhang-duo-mei-ti/9.1.-gai-shu.md)**：演示如何为系统设置声音和视频播放支持，并介绍一些音频和视频应用示例。
* **[配置 FreeBSD 内核](../di-10-zhang-pei-zhi-freebsd-nei-he/10.1.-gai-shu.md)**：解释为何需要配置新内核，并提供配置、构建和安装定制内核的详细说明。
* **[打印](../di-11-zhang-da-yin/11.1.-kuai-su-ru-men.md)**：描述如何在 FreeBSD 上管理打印机，包括横幅页、打印计费和初始设置的信息。
* **[Linux® 二进制兼容层](../di-12-zhang-linux-er-jin-zhi-jian-rong-ceng/12.1.-gai-shu.md)**：介绍 FreeBSD 的 Linux® 兼容特性，并提供许多流行 Linux® 应用程序（如 Oracle® 和 Mathematica®）的详细安装说明。
* **[WINE](../di-13-zhang-wine/13.1.-gai-shu.md)**：介绍 WINE 并提供详细的安装说明，也说明 WINE 如何工作、如何安装图形界面辅助工具、如何在 FreeBSD 上运行 Windows® 应用程序，以及其他技巧和解决办法。
* **[配置、服务、日志与电源管理](../di-14-zhang-pei-zhi-fu-wu-ri-zhi-yu-dian-yuan-guan-li/14.1.-gai-shu.md)**：介绍系统管理员可用来把 FreeBSD 系统调整到最佳性能的参数，也介绍 FreeBSD 中使用的各种配置文件及其位置。
* **[FreeBSD 的引导过程](../di-15-zhang-freebsd-yin-dao-guo-cheng/15.1.-gai-shu.md)**：描述 FreeBSD 的引导过程，并说明如何通过配置选项控制这一过程。
* **[安全](../di-16-zhang-an-quan/16.1.-gai-shu.md)**：介绍许多有助于保持 FreeBSD 系统安全的工具，包括 Kerberos、IPsec 和 OpenSSH。
* **[jail 与容器](../di-17-zhang-jail-yu-rong-qi/17.1.-gai-shu.md)**：描述 jail 框架，以及 jail 相比 FreeBSD 传统 chroot 支持的改进之处。
* **[强制访问控制](../di-19-zhang-qiang-zhi-fang-wen-kong-zhi/19.1.-gai-shu.md)**：解释什么是强制访问控制（MAC），以及如何用这一机制保护 FreeBSD 系统。
* **[安全事件审计](../di-20-zhang-an-quan-shi-jian-shen-ji/20.1.-gai-shu.md)**：介绍什么是 FreeBSD 事件审计、如何安装配置，以及如何检查或监控审计跟踪。
* **[存储](../di-21-zhang-cun-chu/21.1.-gai-shu.md)**：介绍如何在 FreeBSD 中管理存储介质和文件系统，包括物理磁盘、RAID 阵列、光盘和磁带介质、内存盘以及网络文件系统。
* **[GEOM：模块化磁盘转换框架](../di-22-zhang-geom-mo-kuai-hua-ci-pan-zhuan-huan-kuang-jia/22.1.-gai-shu.md)**：介绍 FreeBSD 中的 GEOM 框架是什么，以及如何配置各种受支持的 RAID 级别。
* **[Z 文件系统（ZFS）](../di-23-zhang-z-wen-jian-xi-tong-zfs/23.1.-shi.shen.me.shi.zfs.yu.zhong.bu.tong.md)**：介绍 OpenZFS 存储平台，并提供快速入门指南和在 FreeBSD 下运行 OpenZFS 的高级主题信息。
* **[其他文件系统](../di-24-zhang-qi-ta-wen-jian-xi-tong/24.1.-gai-shu.md)**：考察 FreeBSD 对非原生文件系统（如 ext2、ext3 和 ext4）的支持。
* **[虚拟化](../di-25-zhang-xu-ni-hua/25.1.-gai-shu.md)**：介绍虚拟化系统能提供什么，以及如何与 FreeBSD 配合使用。
* **[本地化](../di-26-zhang-ben-di-hua-i18n-l10n-shi-yong-he-she-zhi/26.1.-gai-shu.md)**：介绍如何使用非英语语言运行 FreeBSD，涉及系统和应用两个层面的本地化。
* **[FreeBSD 更新与升级](../di-27-zhang-freebsd-geng-xin-yu-sheng-ji/27.1.-gai-shu.md)**：解释 FreeBSD-STABLE、FreeBSD-CURRENT 和 FreeBSD 发行版之间的区别，说明哪些用户适合跟踪开发系统，并概述该过程。还介绍用户可用来把系统更新到最新安全发行版的各种方法。
* **[DTrace](../di-28-zhang-dtrace/28.1.-gai-shu.md)**：介绍如何在 FreeBSD 上配置和使用 Sun™ 的 DTrace 工具。动态跟踪通过实时系统分析帮助定位性能问题。
* **[USB 设备模式/USB OTG](../di-29-zhang-usb-she-bei-mo-shi-usb-otg/29.1.-gai-shu.md)**：解释 FreeBSD 中 USB 设备模式和 USB On The Go（USB OTG）的用法。
* **[PPP](../di-31-zhang-ppp/31.1.-gai-shu.md)**：介绍如何在 FreeBSD 中用 PPP 连接远程系统。
* **[电子邮件](../di-32-zhang-dian-zi-you-jian/32.1.-gai-shu.md)**：解释邮件服务器的各个组成部分，并深入浅出地介绍最流行的邮件服务器软件 sendmail 的配置。
* **[网络服务器](../di-33-zhang-wang-luo-fu-wu-qi/33.1.-gai-shu.md)**：提供详细说明和示例配置文件，帮助把 FreeBSD 机器设置为网络文件系统服务器、域名服务器、网络信息系统服务器或时间同步服务器。
* **[防火墙](../di-34-zhang-fang-huo-qiang/34.1.-gai-shu.md)**：解释基于软件的防火墙背后的理念，并详细介绍 FreeBSD 上各种可用防火墙的配置。
* **[高级网络](../di-35-zhang-gao-ji-wang-luo/35.1.-gai-shu.md)**：介绍许多网络主题，包括与 LAN 中的其他计算机共享互联网连接、高级路由主题、无线网络、Bluetooth®、ATM、IPv6 等。
* **[获取 FreeBSD](../fu-lu-a-huo-qu-freebsd/a.1.-jing-xiang-zhan.md)**：列出获取 CDROM 或 DVD 版 FreeBSD 介质的不同来源，以及互联网上可下载和安装 FreeBSD 的各个站点。
* **[参考书目](../fu-lu-b-shu-mu/b.1.-freebsd-xiang-guan-shu-ji.md)**：本书涉及许多不同主题，读者可能希望得到更详细的解释。参考书目列出了正文中引用过的许多优秀书籍。
* **[网络资源](../fu-lu-c-wang-luo-zi-yuan/c.1.-wang-zhan.md)**：介绍 FreeBSD 用户可以发布问题、就 FreeBSD 进行技术交流的众多论坛。
* **[OpenPGP 密钥](../fu-lu-d-openpgp-mi-yao/d.1.-guan-fang-cheng-yuan.md)**：列出若干 FreeBSD 开发者的 PGP 指纹。
