# C.2.邮件列表

邮件列表是向聚焦 FreeBSD 的受众提问或展开技术讨论的最直接途径。FreeBSD 有许多不同主题的邮件列表。将问题发到最合适的列表，总能得到更快、更准确的回复。

技术列表的讨论应保持技术性。

FreeBSD 的所有用户和开发者都应订阅 [FreeBSD 公告邮件列表](https://lists.freebsd.org/subscription/freebsd-announce)。

> **注意**
>
> 要测试 FreeBSD 邮件列表的功能，请使用 [FreeBSD 测试邮件列表](https://lists.freebsd.org/subscription/freebsd-test)。请不要向任何其他列表发送测试消息。

如果不确定该把问题发到哪个列表，请参见[如何从 FreeBSD-questions 邮件列表获得最佳结果](https://docs.freebsd.org/en/articles/freebsd-questions/)。

向任何列表发帖之前，请：

* 阅读[邮件列表常见问题](https://docs.freebsd.org/en/articles/mailing-list-faq/)（FAQ）文档，了解如何更好地使用邮件列表，例如如何避免反复出现的讨论。
* 搜索存档，看看是否已有人发过同样内容。

存档搜索界面包括：

- <https://lists.freebsd.org/search/>（FreeBSD，实验性）
- <https://www.freebsd.org/search/>（DuckDuckGo）

请注意，这也意味着发往 FreeBSD 邮件列表的消息会被永久存档。涉及隐私保护时，可考虑使用一次性的次级邮箱地址，并只发布公开信息。

FreeBSD 提供的存档：

* 不把链接显示为链接。
* 不显示内联图片。
* 不显示 HTML 邮件的 HTML 内容。

FreeBSD 公共邮件列表可[在此](https://lists.FreeBSD.org)查阅。

## C.2.1. 如何订阅或退订

在 <https://lists.FreeBSD.org> 上，单击列表名称即可展开其选项。

订阅后，向 `listname@FreeBSD.org` 发送邮件即可发帖，消息会分发给列表成员。

## C.2.2. 列表基本规则

*所有* FreeBSD 邮件列表都有一些基本规则，使用者必须遵守。违反这些准则会收到 FreeBSD 邮件管理员（[postmaster@FreeBSD.org](mailto:postmaster@FreeBSD.org)）两次书面警告，第三次违规将被从所有 FreeBSD 邮件列表中移除，并被过滤而无法再发帖。我们也很遗憾必须有这样的规则和措施，但如今的互联网环境似乎相当严苛，许多人并未意识到它的某些机制有多么脆弱。

规则如下：

* 任何帖子的主题都应符合所发列表的基本定位。如果列表讨论技术问题，帖子就应包含技术讨论。持续无关的闲聊或谩骂只会贬损邮件列表对所有人的价值，不会被容忍。若要自由讨论、不限定具体主题，应改用 [FreeBSD 闲聊邮件列表](https://lists.freebsd.org/subscription/freebsd-chat)。
* 任何帖子都不应发到超过 2 个邮件列表，且只有确实存在明确而明显的需求时才同时发到 2 个。大多数列表的订阅者重叠很多，除最冷门的组合（如“-stable 与 -scsi”）外，实在没有理由一次发到多个列表。收到 `Cc` 行含多个邮件列表的消息时，回复前请删减 `Cc` 行。*无论原发帖人是谁，回复者仍须对交叉发帖负责。*
* 不允许人身攻击和（争论中的）粗俗言语，对用户和开发者一视同仁。截取或转发私人邮件而未获（也不会获得）许可这类严重违反网络礼仪的行为，虽不会专门强制执行处罚，但会受到谴责。
* 严禁宣传与 FreeBSD 无关的产品或服务，若查明违规者是在发垃圾邮件做广告，将立即封禁。

## C.2.3. 邮件列表的过滤

FreeBSD 邮件列表会经过多种方式过滤，以防垃圾邮件、病毒和其他不受欢迎的邮件传播。本节描述的措施并不涵盖所有用于保护邮件列表的过滤手段。

邮件列表只允许某些类型的附件。邮件分发到邮件列表之前，系统会剥离 MIME 内容类型不在下列名单中的附件。

* application/octet-stream
* application/pdf
* application/pgp-signature
* application/x-pkcs7-signature
* message/rfc822
* multipart/alternative
* multipart/related
* multipart/signed
* text/html
* text/plain
* text/x-diff
* text/x-patch

> **注意**
>
> 有些邮件列表可能允许其他 MIME 内容类型的附件，但上述列表应适用于大多数邮件列表。

如果多部分消息同时包含 text/plain 和 text/html 部分：

- 收件人会收到两部分
- lists.freebsd.org 会呈现 text/plain，并提供查看原始文本的选项（源文本，各部分中包含原始 HTML）。

如果 text/html 没有附带 text/plain：

- 会从 HTML 转换为纯文本。
