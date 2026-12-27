<p align="center">
  <img src="docs/connection.svg" width="246" alt="微信 ClawBot 通过 iLink 连接 ChatGPT Dot">
</p>

<h1 align="center">把 ChatGPT Dot 接进微信</h1>

<p align="center">
  在微信里给 ClawBot 发消息，让你常用的 Dot 自动回复。<br>
  扫码绑定，私有部署，无需另配模型 API Key。
</p>

<p align="center">
  <a href="https://github.com/Eric-Zhang1111/dot-wechat-ilink-skill/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/Eric-Zhang1111/dot-wechat-ilink-skill?style=flat-square&amp;label=Stars"></a>
  <a href="https://github.com/Eric-Zhang1111/dot-wechat-ilink-skill/releases/tag/v1.2.0"><img alt="Release v1.2.0" src="https://img.shields.io/badge/release-v1.2.0-0969da?style=flat-square"></a>
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-13795b?style=flat-square"></a>
</p>

<p align="center">
  <strong>简体中文</strong> · <a href="README.en.md">English</a> · <a href="#cloud">云端收信</a> · <a href="#muse">与 Muse 的区别</a> · <a href="CHANGELOG.md">更新记录</a> · <a href="docs/verification.md">测试与排障</a> · <a href="references/deploy.md">部署指南</a>
</p>

**[v1.2.0 正式版](https://github.com/Eric-Zhang1111/dot-wechat-ilink-skill/releases/tag/v1.2.0)** · [新功能](#v12) · [真机验证范围](docs/verification.md#v12) · [原地升级](references/deploy.md#existing-installations)

已在一个真实账号上验证图片读取、图文合并、语音转写和文档读取。图片回复和文字提醒曾实测送达。微信端已收到并打开一份文档回复。主动附件已通过模拟测试，仍需微信端确认。

> 当前稳定版为 **v1.2.0**，下方的安装和升级指令均指向这个版本。想试用新功能，请单独查看 [v1.3.0 开发预览](https://github.com/Eric-Zhang1111/dot-wechat-ilink-skill/tree/preview/v1.3.0)。

> Fork 扩展：如果希望微信不只聊天，还能按本人明确指令派发指定模型的低风险工作任务，参见 [微信工作任务派发配置](docs/model-dispatch.md)。此功能依赖 Dot 宿主任务能力，不修改 v1.2.0 稳定版或文件上限。

<a id="v12"></a>

## v1.2.0 有什么变化？

先发一张图，紧接着问「这里写了什么？」。同一轮查收到的图片和问题可以交给 Dot 一起回答。PDF 和 Word 文档也支持这样提问。已经在用的账号无需重新绑定。

| 功能 | 使用方法 |
| --- | --- |
| 图文和文档合并 | 开启「合并短句和图文」和对应的附件权限。附件和问题尽量紧接着发。每组只合并一条带附件的消息 |
| 收信诊断 | 查看私有页的「连接状态」。后台超过 130 秒没有成功查收会显示排查建议，打开的页面会尝试接手。关页后没有独立的故障推送 |
| 微信语音 | 开启「接收语音转写」。只用微信提供的转写文字，没有转写时请改发文字 |
| 文档收发 | 支持每份不超过 3 MiB 的 PDF 和 DOCX。DOCX 默认读取前 12,000 个字符，PDF 解析取决于客户端。私有页有两份测试文件 |
| 安装与升级 | [安装脚本](scripts/install.mjs)先检查已有项目，再按差异安装。自定义项目会停下供检查。订阅稍晚生效时页面也能自动出码 |
| 附件提醒 | 开启附件提醒、对应类型和主题，再在 ChatGPT 单独授权具体任务。一次只发一份指定的 ChatGPT 附件 |

> [!IMPORTANT]
> 语音转写、文档和附件提醒默认关闭。开启后请在 ChatGPT 里明确告诉原来的 Dot 可以处理哪些内容，保留原订阅。[查看真机测试步骤](docs/verification.md#v12)。

## 选一种接入方式

两种方式都由你常用的 **ChatGPT Dot** 回复。先试用选基础接入，想在关掉页面后继续聊天就选进阶版。

| | [基础接入](#basic) | [进阶 · 云端收信](#cloud) |
| --- | --- | --- |
| 关闭绑定页后 | 可以让 Dot 手动查收 | 自动查收 |
| 谁发起查收 | 打开的绑定页 | 你自己账号下的 Cloudflare Worker |
| Dot 帮你部署 | 个人私有站点和来信订阅 | 同一套私有站点和订阅，另加专属收信器 |
| 你需要做的 | 确认插件权限、微信扫码 | 另需授权 Cloudflare 和站点服务凭据存储 |

微信需支持 ClawBot。ChatGPT 需提供私有 Sites、插件和 MCP Events。**任选下面一段发给目标 Dot 即可**，无需再发一段订阅指令。

<a id="basic"></a>

## 基础接入

```text
帮我安装 dot-wechat-ilink-skill 1.2.0，把你接进微信并开启私聊文字自动回复。
https://github.com/Eric-Zhang1111/dot-wechat-ilink-skill/tree/v1.2.0
请按仓库说明部署或复用我的私有站点，订阅来信，未绑定时给我扫码入口。
```

1. 打开 Dot 给你的私有页面，用本人微信扫码并确认。已订阅且没有有效二维码时，页面会自动出码。支持对话内扫码的客户端也可在卡片中点「生成微信二维码」。
2. 保持私有页面打开，确认「已绑定」和「事件已订阅」。在 ClawBot 私聊发「请只回复蓝莓 739」，检查是否只收到一条对应回复。

页面关闭或设备休眠可能中断收信。偶尔查一次时，也可以直接让 Dot「用微信助手查一次新消息」。若卡在「等待订阅」，请先看[订阅诊断](docs/verification.md#subscription)。

<a id="cloud"></a>

## 进阶 · 自动部署私有站点和云端收信器

新用户可以直接选这一项。已接入的用户可以用同一段指令升级，**保留原站点、绑定和订阅**。

```text
帮我安装或升级到 dot-wechat-ilink-skill 1.2.0，开启关页后的微信私聊文字自动回复。
https://github.com/Eric-Zhang1111/dot-wechat-ilink-skill/tree/v1.2.0
请按进阶流程自动部署我自己的私有站点和 Cloudflare 云端收信器，复用已有连接。
需要我授权或扫码时再叫我，最后核对关页收信和微信回信。
```

- **你来授权**　按提示确认自己的 Cloudflare 账号，并单独同意将站点服务凭据保存为该 Worker 的加密 Secret。凭据可访问该私有站点的服务接口。不要把密码、令牌或二维码发给任何人。
- **Dot 来部署**　核对已有资源，创建或复用私有站点，订阅来信，按需部署独立收信器。每个人使用自己的账号和资源，项目作者不提供共享收信服务器。
- **关页验收**　关闭所有绑定页，等 Dot 确认后台查收持续更新，再从微信发一句新文字。原私聊只收到一次匹配回复，才算接通。

> [!NOTE]
> 进阶自动部署目前为实验功能。Dot 需要能运行部署命令并安全传递凭据，还需 Cloudflare Workers 权限。没有 Cloudflare 账号时请选择基础接入。云资源和 ChatGPT 使用量按各自账号计算。新触发器可能需要几分钟生效，无法保证秒回或全天无中断。

[进阶部署与停用](references/deploy.md#optional-unattended-delivery) · [实测范围与排障](docs/verification.md#background) · [自动部署脚本](scripts/cloud-setup.mjs)

<a id="muse"></a>

## 为什么 Muse 扫码后就能关页？

微信 iLink 需要有程序持续发起长轮询，等微信把新消息交给它。[Muse 的接入方案](https://github.com/samirlindskog538-web/muse-wechat-ilink-skill/blob/369a9061897c60ad459dc9deecf831251b1ea07c/SKILL.md#L74-L82) 借助运行环境中的后台任务，大约每 5 秒运行一次收信检查脚本。这个间隔描述的是任务调度，不能用来预测回复速度。

在这个项目里，**微信收信和唤醒 Dot 分两步完成**。

1. 私有站点向微信查收消息。基础模式由页面发起，进阶模式由云端收信器每分钟启动一轮，轮内可以连续查收多次。
2. 站点收到私聊文字或已授权的图片、语音转写、文档后，通过 [MCP Events](https://developers.openai.com/plugins/build/mcp-events) 通知 Dot。Dot 按消息编号读取内容并回复原会话。

「已订阅」说明站点已接受订阅，无法单独证明它正在查收微信。云端收信器补上了关页后持续查收的能力。空轮询无需唤醒模型，查收次数也不等于 Dot 可回复的次数。

<details>
<summary>已有版本怎么选？</summary>

- 已经能收发的 0.1.1 和 1.0.0 站点可以直接加装云端收信器，绑定仍有效时无需重扫。
- 新安装请使用 v1.2.0 自带的进阶安装助手和收信器。已有云端收信器工作正常时请直接复用。
- 已经绑定的账号不会重新申请二维码。

</details>

<a id="features"></a>

## 原地升级与功能设置

**绑定仍有效时无需重新扫码。** 升级私有站点后，打开「进阶功能」选择需要的项目。图片、合并和主动提醒默认关闭。用下面这段话可以请原来的 Dot 升级。

```text
请按 https://github.com/Eric-Zhang1111/dot-wechat-ilink-skill/tree/v1.2.0
把我的微信助手原地升级到 1.2.0。保留绑定、数据库、密钥、原订阅和已有收信器。
检查新工具是否可用，给我私有设置页。不要另建任务、重扫或补发旧消息。
```

| 功能 | 怎么用 | 目前的限制 |
| --- | --- | --- |
| 对话内扫码 · 实验 | 在支持 MCP Apps 的私聊卡片中点击取码 | 卡片展示取决于客户端。基础模式收信仍需要打开私有页面 |
| 看图回答 | 开启图片后，给 ClawBot 发一张图片 | 每条最多取 3 张 JPEG 或 PNG，每张最多 3 MiB。Dot 需要支持图片结果 |
| 微信回图 · 实验 | 明确要求 Dot 给一条待回复的私聊回图 | 每条消息只回复一次，可选文字、图片或文档。[如何验证回图](docs/verification.md#outbound) |
| 连发合并 | 连续发送几条短句，Dot 一起读、一次回 | 同轮纯文字 3 秒，含附件 5 秒。最多 6 条、共 3500 字符。首批末条为文字时最多多等 2 秒，附件最多多等 4 秒 |
| 主动提醒 | 保存「日程」等主题，发一条新微信，再在 ChatGPT 授权具体提醒 | 只发给本人。项目不限制会话时长和每小时次数，微信仍可能拒收 |

**每小时只能回复两次吗？** 项目没有给日常回复设置这样的上限。合并会减少发给 Dot 的事件数，实际唤醒仍取决于订阅、任务额度和客户端。微信和 ChatGPT 各自的限制仍然适用。

<details>
<summary>怎么让 Dot 按时发提醒？</summary>

例如，在私有页面把「日程」设为允许的主题，保存后先给 ClawBot 发一条私聊。然后在 ChatGPT 告诉 Dot「明天上午 10 点，按北京时间，用日程主题给我的微信发一句『准备组会』，只发一次」。在适用的账户上由 Dot 创建或复用已授权的任务。次日无需为站点定时续期。站点会尝试复用最近一次有效私聊的会话凭据。微信可能拒收，隔夜送达仍待验证。

首次开启、更改主题列表或恢复收信后，要先给 ClawBot 发一条新私聊。如果旧版本已经清除了会话凭据，升级后也需要发一条。只调整图片或合并选项会保留现有凭据。

云端收信器只负责查收微信。保存主题不会自动创建日程，也不会授权读取邮箱、日历或其他资料。微信拒收、缺少权限或发送结果不明时，停止发送，在 ChatGPT 核对。清空主题可关闭渠道，相关定时任务需单独停用。

</details>

<details>
<summary>Dot 说收到了图片，却看不到画面？</summary>

请让 Dot 在回复前读取图片这条消息，第一张图用 `index=0`。合并后的图片和提问共用同一编号。分开到达时只用带图的编号。原图无法读取时，可能会返回同一张图的缩略图。先查[图片诊断](docs/verification.md#images)，不用反复发图。

需要检查传输时，可在 ChatGPT 请求 Dot 运行 `wechat_media_test`。绑定有效且已开启图片时，它会向微信 CDN 上传一张固定的小测试图，再下载并解密，全程不读你的历史照片，也不发聊天消息。测试图上传后立即回读可能返回 HTTP 400，不能据此判断微信回图失败。请[单独验证真实回图](docs/verification.md#outbound)。

</details>

[逐项验收与排障](docs/verification.md#v12) · [原地升级](references/deploy.md#existing-installations) · [图片与凭据处理](SECURITY.md)

## 哪些消息会交给 Dot？

默认只处理**你本人发给 ClawBot 的私聊文字**。启用图片、文档或语音转写后，只有对应权限开启后新发且时间有效的内容才可按需读取。事件仅包含消息编号。项目不读取微信里的其他会话、群聊、通讯录或朋友圈，也不支持主动群发。

- 登录凭据、图片引用和待回复正文加密存放在自己的私有站点。发送成功后移除正文，未回复内容在 24 小时后过期，下次写入时清理。
- 开启提醒后，站点单独加密保留最近的有效会话凭据。暂停、修改主题列表或解绑会清除凭据。每次绑定保留最近 4096 个提醒编号与主题的组合摘要，用于防止重复发送。
- 不要公开绑定页、二维码、验证码或令牌。涉及私人资料和对外操作，请回 ChatGPT 确认。
- 临时停用可点「暂停收信」。彻底解绑请[按步骤撤销授权](docs/verification.md#disconnect)。

## 开发与验证

使用 Node.js 22.13 或更新版本。离线测试无需安装依赖，也不需要登录微信。

```bash
git clone --branch v1.2.0 https://github.com/Eric-Zhang1111/dot-wechat-ilink-skill.git
cd dot-wechat-ilink-skill
node scripts/doctor.mjs
node scripts/test.mjs
```

[安装流程](AGENTS.md) · [Skill 定义](SKILL.md) · [微信与 MCP 实现](assets/bridge.mjs) · [安全说明](SECURITY.md) · [反馈问题](https://github.com/Eric-Zhang1111/dot-wechat-ilink-skill/issues)

## 致谢与许可

灵感来自 [Muse WeChat iLink Skill](https://github.com/samirlindskog538-web/muse-wechat-ilink-skill)。感谢 [WeChat iLink Muse Bridge](https://github.com/gfydfhcf/wechat-ilink-muse-bridge)、[Weixin Agent Bridge](https://github.com/devinqiu888/weixin-agent-bridge) 和 [Dot WeChat Bridge](https://github.com/Fanch-hui/dot-wechat-bridge) 分享接入经验。

独立社区项目，与微信、腾讯及 OpenAI 无隶属关系。原创代码采用 [MIT](LICENSE) 许可。二维码组件另见 [MIT 声明](references/qr-mit.txt) 和 [Apache 2.0](references/qr-apache.txt)。
