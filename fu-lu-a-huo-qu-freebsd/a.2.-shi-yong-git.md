# A.2.使用 Git

## A.2.1. 介绍

自 2020 年 12 月起，FreeBSD 以 git 作为主要版本控制系统，用于存放 FreeBSD 基本系统的全部源代码及文档。自 2021 年 4 月起，FreeBSD 以 git 作为唯一版本控制系统，用于存放 FreeBSD 全部 Ports。

> **注意**
>
> Git 通常是开发者的工具。用户可能更倾向于使用 `freebsd-update`（[“FreeBSD Update”](../di-27-zhang-freebsd-geng-xin-yu-sheng-ji/27.3.-geng-xin-freebsd.md)）来更新 FreeBSD 基本系统。

本节介绍如何在 FreeBSD 系统上安装 Git，并用它创建 FreeBSD 源代码存储库的本地副本。

## A.2.2. 安装

Git 可以通过 Ports 安装，也可以作为软件包安装：

```sh
# pkg install git
```

## A.2.3. 运行 Git

要把源代码的干净副本获取到本地目录，请使用 `git clone`。这个存放文件的目录称为*工作树*。

Git 用 URL 指定存储库。FreeBSD 有三个不同的存储库：`src` 为 FreeBSD 系统源代码，`doc` 为文档，`ports` 为 FreeBSD Ports。三者都可通过 HTTPS 和 SSH 两种协议访问。例如，URL `https://git.FreeBSD.org/src.git` 使用 `https` 协议指定 `src` 存储库的主分支。

**FreeBSD Git 存储库 URL 表**

| 项目 | Git URL |
| ---- | ------- |
| 通过 HTTPS 只读访问 src 存储库 | `https://git.FreeBSD.org/src.git` |
| 通过 anon-ssh 只读访问 src 存储库 | `ssh://anongit@git.FreeBSD.org/src.git` |
| 通过 HTTPS 只读访问 doc 存储库 | `https://git.FreeBSD.org/doc.git` |
| 通过 anon-ssh 只读访问 doc 存储库 | `ssh://anongit@git.FreeBSD.org/doc.git` |
| 通过 HTTPS 只读访问 ports 存储库 | `https://git.FreeBSD.org/ports.git` |
| 通过 anon-ssh 只读访问 ports 存储库 | `ssh://anongit@git.FreeBSD.org/ports.git` |

项目成员维护的外部镜像也可使用，请参阅[外部镜像](#id-a.2.6.-wai-bu-jing-xiang)一节。

要克隆 FreeBSD 系统源代码存储库的副本：

```sh
# git clone -o freebsd https://git.FreeBSD.org/src.git /usr/src
```

`-o freebsd` 选项指定 origin；按 FreeBSD 文档的惯例，origin 默认为 `freebsd`。由于首次检出必须下载远程存储库的整个分支，可能需要较长时间，请耐心等待。

工作树最初包含 `main` 分支的源代码，对应 CURRENT。若要切换到 13-STABLE：

```sh
# cd /usr/src
# git checkout stable/13
```

工作树可以用 `git pull` 更新。要更新上例创建的 **/usr/src**，请使用：

```sh
# cd /usr/src
# git pull --rebase
```

更新比检出快得多，只传输有变化的文件。

## A.2.4. 基于 Web 的存储库浏览器

FreeBSD 项目使用 cgit 作为基于 Web 的存储库浏览器：<https://cgit.FreeBSD.org/>。

## A.2.5. 面向开发者

关于存储库写权限的信息，请参见 [提交者指南](https://docs.freebsd.org/en/articles/committers-guide/#git-mini-primer)。

## A.2.6. 外部镜像

这些镜像并不托管在 FreeBSD.org，但仍由项目成员维护。欢迎用户和开发者从这些镜像拉取或浏览存储库。`doc` 和 `src` 的 GitHub 存储库接受拉取请求；除此之外，这些镜像的项目工作流程仍在讨论中。

**Codeberg**

- doc：<https://codeberg.org/FreeBSD/freebsd-doc>
- ports：<https://codeberg.org/FreeBSD/freebsd-ports>
- src：<https://codeberg.org/FreeBSD/freebsd-src>

**GitHub**

- doc：<https://github.com/freebsd/freebsd-doc>
- ports：<https://github.com/freebsd/freebsd-ports>
- src：<https://github.com/freebsd/freebsd-src>

**GitLab**

- doc：<https://gitlab.com/FreeBSD/freebsd-doc>
- ports：<https://gitlab.com/FreeBSD/freebsd-ports>
- src：<https://gitlab.com/FreeBSD/freebsd-src>

## A.2.7. 邮件列表

在 FreeBSD 项目中，关于 git 一般用法和问题的主要邮件列表是 [freebsd-git](https://lists.freebsd.org/subscription/freebsd-git)。更多细节（包括提交消息列表）请参见[邮件列表](../fu-lu-c-wang-luo-zi-yuan/c.2.-you-jian-lie-biao.md)一章。

## A.2.8. SSH 主机密钥

* gitrepo.FreeBSD.org 主机密钥指纹：
  * ECDSA 密钥指纹为 `SHA256:seWO5D27ySURcx4bknTNKlC1mgai0whP443PAKEvvZA`
  * ED25519 密钥指纹为 `SHA256:lNR6i4BEOaaUhmDHBA1WJsO7H3KtvjE2r5q4sOxtIWo`
  * RSA 密钥指纹为 `SHA256:f453CUEFXEJAXlKeEHV+ajJfeEfx9MdKQUD7lIscnQI`

* git.FreeBSD.org 主机密钥指纹：
  * ECDSA 密钥指纹为 `SHA256:/UlirUAsGiitupxmtsn7f9b7zCWd0vCs4Yo/tpVWP9w`
  * ED25519 密钥指纹为 `SHA256:y1ljKrKMD3lDObRUG3xJ9gXwEIuqnh306tSyFd1tuZE`
  * RSA 密钥指纹为 `SHA256:jBe6FQGoH4HjvrIVM23dcnLZk9kmpdezR/CvQzm7rJM`

这些指纹也以 SSHFP 记录的形式发布在 DNS 中。
