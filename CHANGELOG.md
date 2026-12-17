# 编辑日志

- 2026.12.17 续完全局三校（第 26-35 章、前言、附录 A-D、分部页与术语表逐句复核）：修正 30.3 的 cgit 存储库链接缺少 `/ports/tree/` 路径、30.5“争先”、30.6“内部控制台”、31.5 与 34.5 标题全角括号、32.7 代码块 DNS 注释、33.4“接管”、33.9“曾经”与第三部分导语“能学到”，并精简 16 处冗余虚词（如“进行”“因此”）；复核英文源对应全部段落、代码块、链接、数字、版本号、图片与表格；全书结构对比 0 差异、H1 同步 0 差异、941 条内部链接 0 问题、路径样式 8 处已知例外、markdownlint 315 个文件 0 issues

- 2026.12.16 完成全书全局三校（第三轮逐句复核）：补译第 23 章章首介绍（ZFS 三大设计目标、OpenZFS、ARC/L2ARC/ZIL），修正 8.1 的 Port 数量（35000→37000）、1.2 的 man(1) 链接、19.1 的“应对安全……”表述、16.7 的 SSH 选项格式；逐节复核第 1-3 章并修正 2.4 单用户模式/第三阶段链接、2.5 键盘布局自指链接、2.6 分区示例链接、2.8 System Hardening 锚点、3.3 chpass 示例锚点等；修复 14.2、16.7、21.5、21.6、25.7、4.5 的失效或自指锚点，补齐 27.7 锚点的 id- 前缀；以脚本交叉核对全书 man 手册引用、Port 引用、外部 URL、年份、数字、段落与列表数量、中英文长度比例、标题编号连续性、图片/表格/示例/提示块/图表编号完整性，发现项逐一人工核实；上游 freebsd-doc 复核至 a6a84b2（手册内容与 04d4762a 相比无变化，仅发布信息更新）；全部校验 0 问题，markdownlint 0 issues

- 2026.12.15 以 freebsd-doc main（04d4762a）为基准完成全书逐句深度校对：第 1-35 章、前言与附录 A-D、术语表逐句对照原文，修正事实性错误、漏译（如 ZFS 发送流选项 `-w` 对未加密数据集的等价说明）、版本过时、机翻腔与用词不当；统一术语（release→发行版、Ports Collection→Ports、provider 保留英文、base system→基本系统）；统一正文路径与 IP 为加粗格式；清理 AsciiDoc 残留（`::` 定义列表、行尾 `+` 续行、`man:` 宏、表格内 HTML）；规范附录 C 与前言的小节编号；修复全书内部链接与锚点（含 17.12 文件名、23.4/23.6 节号错位等）；新增本地校验工具（结构、H1 同步、技术要素、路径格式、内部链接五项检查），全部 0 问题；markdownlint 0 issues

- 2026.12.14 以 freebsd-doc main（<https://github.com/freebsd/freebsd-doc/commit/04d4762a1c2d023e41c42e4be0807c764d5cbee1>）为英文基准逐章重译全书：第 1-35 章、前言及附录 A-C 按原文重写（H2 节对应独立文件，H3/H4 保留在文件内）；术语表、附录 D 与各部分介绍页经核对与基准一致，保持原样；同时按当前标题同步目录与节文件 slug（11 个目录、50 个文件改名，SUMMARY 与全书内部链接一并更新）；全文 markdownlint 0 issues

- 2026.12.11 全书按 en 基准（freebsd-doc @ e050e65）完成一轮系统修订与回归：结构对账（35 章 + 4 附录 + 前言，H1-H4 与 SUMMARY 一致）；修正事实性错误、漏译、机翻腔、版本过时与文字错误；统一术语（repository→存储库、base system→基本系统、bug 保留、第二人称“你”、集合 Ports/单个 Port 大写、jail 正文小写）；H1/SUMMARY 统一 6 条标题（13.5、15.3、18.3、22.6、22.7、33.5）并手动同步 mu-lu.md；附录 B `b.4` slug 由“开发指南”改为“期刊、学报与杂志”并同步 SUMMARY 与链接；修复 MD034 裸 URL；全量 markdownlint 0 issues、692 条内部链接无缺失
- 2026.10.18 同步上游至 <https://github.com/freebsd/freebsd-doc/commit/e050e65347c6967f74ed9ff20f19e3eef91c0857>（第 18 章 OCI 容器从 2 节扩展到 17 节，新增官方镜像存储库位置、Podman 简介与安装、配置网络、导入并运行容器、构建自定义镜像、高级用法、跨架构测试、故障排除等章节；第 27 章新增 27.2 介绍节（主要版本与次要版本、更新与升级、升级路径），原 27.2-27.9 顺延为 27.3-27.10，`make kernel` 拆分为 `make buildkernel` 与 `make installkernel`；概述版本号更新为 15.1/14.5-RELEASE；第 5 章新增 NVIDIA 驱动 580；第 9 章 Jitsi 状态更新并新增 Discord；第 2 章镜像菜单 HTTP 改 HTTPS；第 13 章 Ports 路径 emulator 改 emulators；第 21 章删除过时的 sysinstall/gbde 注意事项；第 34 章及附录 A/B 链接升级 HTTPS；附录 A 官方站点新增法国、社区镜像新增阿塞拜疆）
- 2026.7.20 同步第 23 章 ZFS 至 <https://github.com/freebsd/freebsd-doc/commit/f8d86635bc2f2d2706a1f084c0bbc260468e489f>（H2 从 8 节扩展到 10 节，新增 ZFS 原生加密、引导环境等章节；重写 Tuning；删除 ZFS on i386；新增 RAID-Z 扩展、dRAID、特殊分配类、热备与 zfsd、TRIM、池检查点、块克隆、书签、快照持有、可恢复传输、纠错接收、项目配额、重写已有数据、NFSv4 ACL、ARC 大小与监控、同步写入 ZIL 与 SLOG、直接 I/O、recordsize 与 volblocksize、导入 GELI 加密池等小节）
- 2026.7.16 同步第 17 章 jail 至 <https://github.com/freebsd/freebsd-doc/commit/56ba04a704e911e7f8f87be271f31f1dedc8f793>（H2 从 9 节扩展到 16 节，新增 VNET jail、Linux jail、NAT 和端口转发、服务 jail、从 jail 内部管理、更多 jail 选项、jail 与 ZFS 等章节）
- 2026.6.29 同步最新
- 2026.6.2 第 32-34 章校对完成
- 2026.6.2 第 17-25 章校对完成
- 2026.5.26 进行更新
- 2025.12.1 仅更新 handbook/cutting-edge 到 <https://cgit.freebsd.org/doc/commit/?id=099e57c42a>
- 2025.8.15 同步至 <https://github.com/freebsd/freebsd-doc/commit/f6d5b57b005213d676aa958f48ea1315ee682aff>
- 2025.5.2 机器翻译至 <https://github.com/freebsd/freebsd-doc/commit/8f28a757b13aa8d1db6528453b4bd9df776271e9>
- 2024.9.28
  - 2.1 校对完成
  - 2.2 校对完成
  - 2.3 校对完成
  - 2.4 校对完成
  - 2.5 校对完成
  - 2.6 校对完成
  - 2.7 校对完成
  - 2.8 校对完成
  - 2.9 校对完成
  - 2.10 校对完成
- 2024.9.27
  - 1.1 校对完成
  - 1.2 校对完成
  - 1.3 校对完成
