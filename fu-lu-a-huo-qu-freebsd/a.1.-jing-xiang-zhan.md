# A.1.镜像站

FreeBSD 项目的官方镜像站由项目集群管理员运维的多台机器组成，并通过 GeoDNS 将用户导向最近的可用镜像站。目前的站点分布在澳大利亚、巴西、法国、日本（两个站点）、马来西亚、南非、瑞典、台湾、美国（加利福尼亚州两个站点、伊利诺伊州两个站点，以及新泽西州和华盛顿州）。

官方镜像服务：

| 服务名称 | 协议 | 更多信息 |
| -------- | ---- | -------- |
| **cgit.FreeBSD.org** | [https](https://cgit.FreeBSD.org/) | FreeBSD Git 存储库的 Web 界面。 |
| **docs.FreeBSD.org** | [https](https://docs.FreeBSD.org/) | FreeBSD 文档门户。 |
| **download.FreeBSD.org** | [https](https://download.FreeBSD.org/) [ftp](ftp://download.FreeBSD.org/pub/FreeBSD/) | 内容与 `ftp.FreeBSD.org` 相同，`ftp` 是旧名称；推荐使用 `download.FreeBSD.org`。 |
| **git.FreeBSD.org** | 可通过 `https` 和 `ssh` 使用 git | 更多详情见[使用 Git](./a.2.-shi-yong-git.md)一节。 |
| **pkg.FreeBSD.org** | [pkg(8)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=8&format=html) 通过 `http` 和 `https` | [pkg(8)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=8&format=html) 程序使用的 FreeBSD 官方软件包存储库。 |
| **vuxml.FreeBSD.org** / [**www.VuXML.org**](https://www.vuxml.org/) | [https](https://www.vuxml.org/) | FreeBSD 项目 VuXML 网页。`pkg audit` 从此服务获取漏洞列表。 |
| [**www.FreeBSD.org**](https://www.FreeBSD.org/) | [https](https://www.FreeBSD.org/) | FreeBSD 网站。 |

所有官方镜像站均支持 IPv4 和 IPv6。

<http://ftp-archive.FreeBSD.org> 不在 GeoDNS 基础设施内，仅托管于单一地点（美国）。

项目正在寻找新的站点；有意赞助者请联系集群管理员团队了解更多信息。

**download.FreeBSD.org** 和 **pkg.FreeBSD.org** 通过 [Fastly](https://www.fastly.com) CDN 提供服务，为 FreeBSD 镜像和软件包提供加速、缓存与全球带宽分发。

社区及其他公司维护的镜像列表：

| 区域 | 主机名 | 协议 |
| ---- | ------ | ---- |
| 澳大利亚 | ftp.au.FreeBSD.org | [http](http://ftp.au.FreeBSD.org/pub/FreeBSD) [http_v6](http://ftp.au.FreeBSD.org/pub/FreeBSD) [rsync](rsync://ftp.au.FreeBSD.org) [rsync_v6](rsync://ftp.au.FreeBSD.org) |
| | ftp3.au.FreeBSD.org | [http](http://ftp3.au.FreeBSD.org/pub/FreeBSD) [ftp](ftp://ftp3.au.FreeBSD.org/pub/FreeBSD) [rsync](rsync://ftp3.au.FreeBSD.org) |
| 阿塞拜疆 | ftp1.az.FreeBSD.org | [http](http://ftp1.az.FreeBSD.org/pub/FreeBSD) [rsync](rsync://ftp1.az.FreeBSD.org) |
| 巴西 | ftp2.br.FreeBSD.org | [http](http://ftp2.br.FreeBSD.org/FreeBSD) [rsync](rsync://ftp2.br.FreeBSD.org) [rsync_v6](rsync://ftp2.br.FreeBSD.org) |
| | ftp3.br.FreeBSD.org | [http](http://ftp3.br.FreeBSD.org/pub/FreeBSD) [ftp](ftp://ftp3.br.FreeBSD.org/pub/FreeBSD) [rsync](rsync://ftp3.br.FreeBSD.org) |
| 保加利亚 | ftp.bg.FreeBSD.org | [ftp](ftp://ftp.bg.FreeBSD.org/pub/FreeBSD) [ftp_v6](ftp://ftp.bg.FreeBSD.org/pub/FreeBSD) [rsync](rsync://ftp.bg.FreeBSD.org) [rsync_v6](rsync://ftp.bg.FreeBSD.org) |
| 捷克 | ftp.cz.FreeBSD.org | [http](http://ftp.cz.FreeBSD.org/pub/FreeBSD) [http_v6](http://ftp.cz.FreeBSD.org/pub/FreeBSD) [rsync](rsync://ftp.cz.FreeBSD.org) [rsync_v6](rsync://ftp.cz.FreeBSD.org) |
| 丹麦 | ftp.dk.FreeBSD.org | [http](http://ftp.dk.FreeBSD.org/FreeBSD/) [http_v6](http://ftp.dk.FreeBSD.org/FreeBSD/) [ftp](ftp://ftp.dk.FreeBSD.org/FreeBSD/) [ftp_v6](ftp://ftp.dk.FreeBSD.org/FreeBSD/) [rsync](rsync://ftp.dk.FreeBSD.org/FreeBSD/) [rsync_v6](rsync://ftp.dk.FreeBSD.org/FreeBSD/) |
| 芬兰 | ftp.fi.FreeBSD.org | [ftp](ftp://ftp.fi.FreeBSD.org/pub/FreeBSD) |
| 法国 | ftp.fr.FreeBSD.org | [http](http://ftp.fr.FreeBSD.org/pub/FreeBSD) [http_v6](http://ftp.fr.FreeBSD.org/pub/FreeBSD) [ftp](ftp://ftp.fr.FreeBSD.org/pub/FreeBSD) [ftp_v6](ftp://ftp.fr.FreeBSD.org/pub/FreeBSD) [rsync](rsync://ftp.fr.FreeBSD.org) [rsync_v6](rsync://ftp.fr.FreeBSD.org) |
| | ftp3.fr.FreeBSD.org | [ftp](ftp://ftp3.fr.FreeBSD.org/pub/FreeBSD) |
| | ftp6.fr.FreeBSD.org | [http](http://ftp6.fr.FreeBSD.org/pub/FreeBSD) [ftp](ftp://ftp6.fr.FreeBSD.org/pub/FreeBSD) [rsync](rsync://ftp6.fr.FreeBSD.org) |
| 德国 | ftp.de.FreeBSD.org | [http](http://ftp.de.FreeBSD.org/FreeBSD) [http_v6](http://ftp.de.FreeBSD.org/FreeBSD) [https](https://ftp.de.FreeBSD.org/FreeBSD) [https_v6](https://ftp.de.FreeBSD.org/FreeBSD) [ftp](ftp://ftp.de.FreeBSD.org/pub/FreeBSD) [ftp_v6](ftp://ftp.de.FreeBSD.org/pub/FreeBSD) [rsync](rsync://ftp.de.FreeBSD.org/FreeBSD) [rsync_v6](rsync://ftp.de.FreeBSD.org/FreeBSD) |
| | ftp1.de.FreeBSD.org | [http](http://ftp1.de.FreeBSD.org/pub/FreeBSD) [http_v6](http://ftp1.de.FreeBSD.org/pub/FreeBSD) [ftp](ftp://ftp1.de.FreeBSD.org/pub/FreeBSD) [ftp_v6](ftp://ftp1.de.FreeBSD.org/pub/FreeBSD) [rsync](rsync://ftp1.de.FreeBSD.org) [rsync_v6](rsync://ftp1.de.FreeBSD.org) |
| | ftp2.de.FreeBSD.org | [http](http://ftp2.de.FreeBSD.org/pub/FreeBSD) [http_v6](http://ftp2.de.FreeBSD.org/pub/FreeBSD) [ftp](ftp://ftp2.de.FreeBSD.org/pub/FreeBSD) [ftp_v6](ftp://ftp2.de.FreeBSD.org/pub/FreeBSD) [rsync](rsync://ftp2.de.FreeBSD.org) [rsync_v6](rsync://ftp2.de.FreeBSD.org) |
| | ftp5.de.FreeBSD.org | [ftp](ftp://ftp5.de.FreeBSD.org/pub/FreeBSD) [ftp_v6](ftp://ftp5.de.FreeBSD.org/pub/FreeBSD) |
| | ftp7.de.FreeBSD.org | [http](http://ftp7.de.FreeBSD.org/pub/FreeBSD) [http_v6](http://ftp7.de.FreeBSD.org/pub/FreeBSD) [ftp](ftp://ftp7.de.FreeBSD.org/pub/FreeBSD) [ftp_v6](ftp://ftp7.de.FreeBSD.org/pub/FreeBSD) |
| 希腊 | ftp.gr.FreeBSD.org | [http](http://ftp.gr.FreeBSD.org/pub/FreeBSD) [http_v6](http://ftp.gr.FreeBSD.org/pub/FreeBSD) [ftp](ftp://ftp.gr.FreeBSD.org/pub/FreeBSD) [ftp_v6](ftp://ftp.gr.FreeBSD.org/pub/FreeBSD) |
| | ftp2.gr.FreeBSD.org | [http](http://ftp2.gr.FreeBSD.org/pub/FreeBSD) [http_v6](http://ftp2.gr.FreeBSD.org/pub/FreeBSD) [ftp](ftp://ftp2.gr.FreeBSD.org/pub/FreeBSD) [ftp_v6](ftp://ftp2.gr.FreeBSD.org/pub/FreeBSD) [rsync](rsync://ftp2.gr.FreeBSD.org) |
| 日本 | ftp.jp.FreeBSD.org | [http](http://ftp.jp.FreeBSD.org/pub/FreeBSD) [http_v6](http://ftp.jp.FreeBSD.org/pub/FreeBSD) [ftp](ftp://ftp.jp.FreeBSD.org/pub/FreeBSD) [ftp_v6](ftp://ftp.jp.FreeBSD.org/pub/FreeBSD) [rsync](rsync://ftp.jp.FreeBSD.org) [rsync_v6](rsync://ftp.jp.FreeBSD.org) |
| | ftp2.jp.FreeBSD.org | [ftp](ftp://ftp2.jp.FreeBSD.org/pub/FreeBSD) [rsync](rsync://ftp2.jp.FreeBSD.org) [rsync_v6](rsync://ftp2.jp.FreeBSD.org) |
| | ftp3.jp.FreeBSD.org | [http](http://ftp3.jp.FreeBSD.org/pub/FreeBSD) [rsync](rsync://ftp3.jp.FreeBSD.org) |
| | ftp4.jp.FreeBSD.org | [ftp](ftp://ftp4.jp.FreeBSD.org/pub/FreeBSD) |
| | ftp6.jp.FreeBSD.org | [http](http://ftp6.jp.FreeBSD.org/pub/FreeBSD) [http_v6](http://ftp6.jp.FreeBSD.org/pub/FreeBSD) [ftp](ftp://ftp6.jp.FreeBSD.org/pub/FreeBSD) [ftp_v6](ftp://ftp6.jp.FreeBSD.org/pub/FreeBSD) [rsync](rsync://ftp6.jp.FreeBSD.org) [rsync_v6](rsync://ftp6.jp.FreeBSD.org) |
| 哈萨克斯坦 | mirror.ps.kz | [http](http://mirror.ps.kz/freebsd) [ftp](ftp://mirror.ps.kz/freebsd) |
| | mirror.neolabs.kz | [http](http://mirror.neolabs.kz/freebsd) [ftp](ftp://mirror.neolabs.kz/freebsd) |
| 韩国 | ftp.kr.FreeBSD.org | [http](http://ftp.kr.FreeBSD.org/pub/FreeBSD) [https](https://ftp.kr.FreeBSD.org/pub/FreeBSD) [ftp](ftp://ftp.kr.FreeBSD.org/pub/FreeBSD) [rsync](rsync://ftp.kr.FreeBSD.org) |
| | ftp2.kr.FreeBSD.org | [rsync](rsync://ftp2.kr.FreeBSD.org) |
| 拉脱维亚 | ftp.lv.FreeBSD.org | [http](http://ftp.lv.FreeBSD.org/freebsd) [ftp](ftp://ftp.lv.FreeBSD.org/freebsd) |
| 荷兰 | ftp.nl.FreeBSD.org | [http](http://ftp.nl.FreeBSD.org/pub/FreeBSD) [http_v6](http://ftp.nl.FreeBSD.org/pub/FreeBSD) [ftp](ftp://ftp.nl.FreeBSD.org/pub/FreeBSD) [ftp_v6](ftp://ftp.nl.FreeBSD.org/pub/FreeBSD) [rsync](rsync://ftp.nl.FreeBSD.org) [rsync_v6](rsync://ftp.nl.FreeBSD.org) |
| | ftp2.nl.FreeBSD.org | [http](http://ftp2.nl.FreeBSD.org/pub/FreeBSD) [ftp](ftp://ftp2.nl.FreeBSD.org/pub/FreeBSD) [rsync](rsync://ftp2.nl.FreeBSD.org) |
| | mirror.nl.altushost.com | [https](https://mirror.nl.altushost.com/FreeBSD) |
| 新西兰 | ftp.nz.FreeBSD.org | [http](http://ftp.nz.FreeBSD.org/pub/FreeBSD) [ftp](ftp://ftp.nz.FreeBSD.org/pub/FreeBSD) |
| 挪威 | ftp.no.FreeBSD.org | [ftp](ftp://ftp.no.FreeBSD.org/pub/FreeBSD) [ftp_v6](ftp://ftp.no.FreeBSD.org/pub/FreeBSD) [rsync](rsync://ftp.no.FreeBSD.org) [rsync_v6](rsync://ftp.no.FreeBSD.org) |
| 波兰 | ftp.pl.FreeBSD.org | [http](http://ftp.pl.FreeBSD.org/pub/FreeBSD) [http_v6](http://ftp.pl.FreeBSD.org/pub/FreeBSD) [ftp](ftp://ftp.pl.FreeBSD.org/pub/FreeBSD) [rsync](rsync://ftp.pl.FreeBSD.org) [rsync_v6](rsync://ftp.pl.FreeBSD.org) |
| 俄罗斯 | ftp.ru.FreeBSD.org | [http](http://ftp.ru.FreeBSD.org/pub/FreeBSD) [http_v6](http://ftp.ru.FreeBSD.org/pub/FreeBSD) [ftp](ftp://ftp.ru.FreeBSD.org/pub/FreeBSD) [ftp_v6](ftp://ftp.ru.FreeBSD.org/pub/FreeBSD) [rsync](rsync://ftp.ru.FreeBSD.org) [rsync_v6](rsync://ftp.ru.FreeBSD.org) |
| | ftp2.ru.FreeBSD.org | [https](https://ftp2.ru.FreeBSD.org/pub/FreeBSD) [ftp](ftp://ftp2.ru.FreeBSD.org/pub/FreeBSD) [rsync](rsync://ftp2.ru.FreeBSD.org) |
| 斯洛文尼亚 | ftp.si.FreeBSD.org | [http](http://ftp.si.FreeBSD.org/pub/FreeBSD) [http_v6](http://ftp.si.FreeBSD.org/pub/FreeBSD) [ftp](ftp://ftp.si.FreeBSD.org/pub/FreeBSD) [ftp_v6](ftp://ftp.si.FreeBSD.org/pub/FreeBSD) |
| 南非 | ftp2.za.FreeBSD.org | [http](http://ftp2.za.FreeBSD.org/pub/FreeBSD) [http_v6](http://ftp2.za.FreeBSD.org/pub/FreeBSD) [ftp_v6](ftp://ftp2.za.FreeBSD.org/pub/FreeBSD) |
| | ftp4.za.FreeBSD.org | [http](http://ftp4.za.FreeBSD.org/pub/FreeBSD) [ftp](ftp://ftp4.za.FreeBSD.org/pub/FreeBSD) [rsync](rsync://ftp4.za.FreeBSD.org) |
| 瑞典 | ftp.se.FreeBSD.org | [http](http://ftp.se.FreeBSD.org/pub/FreeBSD) [http_v6](http://ftp.se.FreeBSD.org/pub/FreeBSD) [ftp](ftp://ftp.se.FreeBSD.org/pub/FreeBSD) [ftp_v6](ftp://ftp.se.FreeBSD.org/pub/FreeBSD) [rsync](rsync://ftp.se.FreeBSD.org) [rsync_v6](rsync://ftp.se.FreeBSD.org) |
| | mirror.se.altushost.com | [https](https://mirror.se.altushost.com/FreeBSD) |
| 台湾 | ftp4.tw.FreeBSD.org | [https](https://ftp4.tw.FreeBSD.org/pub/FreeBSD) [ftp](ftp://ftp4.tw.FreeBSD.org/pub/FreeBSD) [rsync](rsync://ftp4.tw.FreeBSD.org) |
| | ftp5.tw.FreeBSD.org | [http](http://ftp5.tw.FreeBSD.org/pub/FreeBSD) [ftp](ftp://ftp5.tw.FreeBSD.org/pub/FreeBSD) |
| 乌克兰 | ftp.ua.FreeBSD.org | [http](http://ftp.ua.FreeBSD.org/pub/FreeBSD) [ftp](ftp://ftp.ua.FreeBSD.org/pub/FreeBSD) [ftp_v6](ftp://ftp.ua.FreeBSD.org/pub/FreeBSD) [rsync](rsync://ftp.ua.FreeBSD.org) [rsync_v6](rsync://ftp.ua.FreeBSD.org) |
| 英国 | ftp.uk.FreeBSD.org | [http](http://ftp.uk.FreeBSD.org/pub/FreeBSD) [http_v6](http://ftp.uk.FreeBSD.org/pub/FreeBSD) [ftp](ftp://ftp.uk.FreeBSD.org/pub/FreeBSD) [ftp_v6](ftp://ftp.uk.FreeBSD.org/pub/FreeBSD) [rsync](rsync://ftp.uk.FreeBSD.org) [rsync_v6](rsync://ftp.uk.FreeBSD.org) |
| | ftp2.uk.FreeBSD.org | [http](http://ftp2.uk.FreeBSD.org/pub/FreeBSD) [http_v6](http://ftp2.uk.FreeBSD.org/pub/FreeBSD) [https](https://ftp2.uk.FreeBSD.org/pub/FreeBSD) [https_v6](https://ftp2.uk.FreeBSD.org/pub/FreeBSD) [ftp](ftp://ftp2.uk.FreeBSD.org/pub/FreeBSD) [ftp_v6](ftp://ftp2.uk.FreeBSD.org/pub/FreeBSD) |
| 美国 | ftp11.FreeBSD.org | [http](http://ftp11.FreeBSD.org/pub/FreeBSD) [http_v6](http://ftp11.FreeBSD.org/pub/FreeBSD) [ftp](ftp://ftp11.FreeBSD.org/pub/FreeBSD) [ftp_v6](ftp://ftp11.FreeBSD.org/pub/FreeBSD) [rsync](rsync://ftp11.FreeBSD.org) [rsync_v6](rsync://ftp11.FreeBSD.org) |
| | ftp14.FreeBSD.org | [ftp](ftp://ftp14.FreeBSD.org/pub/FreeBSD) [rsync](rsync://ftp14.FreeBSD.org)（原官方一级镜像） |
| | ftp5.FreeBSD.org | [http](http://ftp5.FreeBSD.org/pub/FreeBSD) [http_v6](http://ftp5.FreeBSD.org/pub/FreeBSD) [ftp](ftp://ftp5.FreeBSD.org/pub/FreeBSD) [ftp_v6](ftp://ftp5.FreeBSD.org/pub/FreeBSD) |

社区镜像支持的协议列表最后更新于 2022-01-31，不保证是最新的。
