---
title: "各家 Agent 与云端模型服务:一份对照"
description: 把编程 Agent(命令行与桌面)与模型服务拆成三层来比:哪家的 harness 好用、模型从哪儿买、订阅和按量计费各适合谁。
summary: 模型、模型服务、Agent 是三层东西,混着谈只会得出半对半错的结论。把 2026 年底的编程 Agent(命令行与桌面)和各类模型服务渠道放在一起对照,给出核到的订阅价格、计费结构,以及个人、团队、产品三类场景的选择顺序。
category: AI工具
tags: [AI Agent, 大模型, API, 云计算, 编程工具]
recommend: false
date: 2026-12-14
---

# 各家 Agent 与云端模型服务:一份对照

## 前言

讨论的重心变了。前两年大家比的是"哪个模型强",现在比的是"哪家的 Agent 好用"。这两件事不在同一个层面上:模型是发电厂,Agent 是把电接到你桌上的线路和开关,模型服务是你买电的方式,包月、按度,或者从转售商手里批发。混在一起谈,很容易得出"Claude 比 GPT 强""订阅比 API 划算"这类半对半错的结论。

先把层次拆开,再看每一层在 2026 年底长成了什么样。

## 三层,不是一回事

- **模型**决定能力上限:权重、训练方法、上下文长度。
- **模型服务**决定你怎么用它:谁把模型跑起来、按什么计费、带不带缓存和批处理、数据存在哪个区域、能不能微调。
- **Agent** 决定模型能看见什么、能动手做什么。读写文件、执行命令、调用 MCP 工具、开子 Agent、权限确认和沙箱,都在这一层。

同一个人说"我在用 Claude",可能指订阅了 claude.ai,可能在 Claude Code 里敲命令,也可能在调 Anthropic 的 API。三者的账单和能做的事完全不同。

再往外还有两层分销:云平台(AWS Bedrock、Google Cloud)把模型打包进企业账号,聚合器(OpenRouter)把几百个模型塞进一个接口。

## Agent 这一层
下面按入口分:命令行与桌面一类的编程 Agent、以云端异步为主的自主 Agent、以及办公型的桌面 Agent。IDE 原生的产品(如 Cursor)这次没有逐家展开。

| 产品 | 厂商 | 主要形态 | 模型 | 计费入口 |
|---|---|---|---|---|
| Claude Code | Anthropic | 终端、VS Code/JetBrains、桌面 App、Web | Claude,终端与 IDE 也可接第三方 | Claude 订阅 / Console |
| Codex | OpenAI | 终端、IDE 扩展、ChatGPT 桌面 App、云端任务 | GPT 系列 | ChatGPT 计划 / API |
| Antigravity(含 CLI) | Google | App、CLI、IDE 扩展、SDK | Gemini 4,含合作模型 | 免费档 / AI Pro·Ultra / 企业 |
| Grok Build | xAI | 桌面 Agents Window、终端 | Grok | grok.com 套餐 |
| Qwen Code | 阿里 | 终端、桌面、Web、编辑器、聊天 | Qwen,也接别家协议与本地模型 | Qwen 订阅 / API key |
| Kimi Code CLI | 月之暗面 | 终端 TUI、浏览器、远程控制 | Kimi,也可配别家 | Kimi Code 订阅 / API |
| opencode | anomalyco,开源 MIT | 终端 TUI、桌面 App(beta)、Web | 任意 provider | OpenCode Go $10/月 / Console / API |
| GLM(Z.ai) | 智谱 | ZCode,及 20+ 工具的插件式接入 | GLM-5.4 / 5.3 / 5.3-Flash | GLM Coding Plan |
| WorkBuddy | 腾讯云 CodeBuddy 团队 | 桌面 App、移动端、云端沙箱 | 多模型(Kimi、MiniMax、GLM、DeepSeek、混元等) | 积分订阅 / 企业版 |
| Devin | Cognition | Web 工作台、嵌入 IDE、终端 CLI、Slack | 自家路由 | 个人 / 团队订阅,按量 |
| GitHub Copilot | GitHub / 微软 | CLI、桌面 App、IDE、GitHub.com 与移动端 | 多模型,可自带密钥 | Copilot 订阅,含 AI credits |
| Manus | Manus AI | Web、桌面 App、移动端 | 多模型 | 订阅(个人 / 团队) |

Claude Code 是这个形态最早的样板之一,现在已经铺到终端、VS Code、JetBrains、桌面应用和 Web 五个面。五处接的是同一个引擎,仓库里的 CLAUDE.md、设置和 MCP 配置在哪儿都生效。它厚的地方在 harness:skills 打包可复用的流程,hooks 在动作前后跑脚本,subagent 并行拆活,往外还有 Agent SDK 让你拿它的工具和权限模型搭自己的 Agent。终端、VS Code 和 JetBrains 里也能接第三方模型服务商,不过最顺的体验还是配 Claude。

Codex 更像"产品加平台"的组合:它既在 ChatGPT 的计划里,也在 API 里,底下还有一套 Agents API 负责沙箱、会话、工具和追踪。你要自己搭 Agent,不必从零写会话管理和隔离环境;代价是整个工作流被推向 OpenAI 的托管环境。用它的团队通常已经有 ChatGPT 的席位,顺手就用了。

Google 今年做了一次容易被忽略的调整。老的 Gemini CLI 收缩成面向 Gemini Code Assist 企业许可的工具,官方明说它不为 Gemini 4 系列调优;免费用户和 AI Pro/Ultra 订阅者的个人入口,在 6 月迁到了 Antigravity。现在 Antigravity 这个名字下面挂着 App、CLI、IDE 扩展和 SDK,定价页上免费档给 Gemini 4 Hydrogen,Pro/Ultra 解锁更多模型,还把 Claude Sonnet 5.5 和 Opus 5.5 作为合作模型列了出来。

Grok Build 是 xAI 的编程 Agent,桌面端叫 Agents Window,终端里是 `grok` 命令,支持 headless 运行和给编辑器用的 ACP 协议。功能表和别家高度重合:Plan 模式、Find Issues 逐行审查、worktree、子 Agent、后台 Agent。它的现实处境是生态还在铺,模型和计费都挂在 grok.com 的套餐里。

Qwen Code 是这批里模型自由度最大的一家。它开源(Apache-2.0),OpenAI、Anthropic、Gemini、Qwen 四种协议都接,也能指向 Ollama 或 vLLM 跑本地模型;形态从终端一直铺到桌面、Web、VS Code/Zed/JetBrains,甚至钉钉、微信、飞书这类聊天入口,并给出 TS、Python、Java 三套 SDK。对国内团队来说,"壳可以自己改、模型可以自己换"是它最实在的卖点。

Kimi 这边,老的 Python 版 Kimi CLI 已经归档,官方让它下线,新的叫 Kimi Code CLI:TypeScript 写的终端 TUI,另有浏览器界面和远程控制。登录可以走 Kimi Code 的 OAuth,也可以用开放平台的 API key;想接 Anthropic、OpenAI、Google 的模型,改 `~/.kimi-code/config.toml` 就行。它的订阅要分清:Kimi API 开放平台只有按量计费,没有订阅制;订阅在 Kimi 会员和 Kimi Code 这两条产品线上,别把三者的账单混为一谈。

opencode 走的是纯开源路线:MIT 协议,终端 TUI、桌面 App(beta)和 Web 三种形态,内置 build、plan 两个 Agent 加一个 general 子 Agent。它自己不押注模型,`/connect` 接几十家 provider,也能接本地模型。官方另提供 OpenCode Console 和每月 $10 的 OpenCode Go 订阅。

GLM 的位置又不同:智谱卖模型额度和一整套编码套餐,Agent 由用户自己挑。GLM Coding Plan 覆盖 GLM-5.4、5.3、5.3-Flash,官方列出的可用工具包括 ZCode、Claude Code、Codex、OpenCode、Cline、OpenClaw 等 20 多个,Lite、Pro、Max 三档按 credits 计。自有入口是 ZCode,但不是唯一选择。

WorkBuddy 是腾讯云 CodeBuddy 团队的桌面 Agent 工作台,2026 年 3 月 9 日公测,和偏开发的 CodeBuddy 共用底座,它自己面向办公。它的入口不在终端:Windows/macOS 客户端、移动端和云端沙箱都在,本地模式直接读文件,云端沙箱落在腾讯云机房。三种模式 Craft、Plan、Ask 分别对应直接执行、先出方案、只谈不动手。模型可组合,内置 Kimi、MiniMax、GLM、DeepSeek、混元等,也支持填自己的 API key;Skills 兼容 OpenClaw 生态,MCP 能挂外部工具,企业微信、腾讯文档、腾讯会议是原生集成。拿它和前面的编程 Agent 比,差异在交付物:Claude Code 这类交的是代码改动,WorkBuddy 交的是 PPT、Excel、报表、网页。

Devin 走的是另一条路:它把自己定位成"能干三小时活"的自主软件工程师,主界面是云端 Web 工作台,里面带 shell、IDE 和浏览器,你可以在它干活时接过去;终端另有 Devin CLI,长任务用 `/handoff` 交回云端。它卖的是并行处理积压任务,不是逐行结对。

GitHub Copilot 则是入口最全的一家:CLI、桌面 App、各家 IDE、GitHub.com 和移动端,外加 PR 审查、定时自动化、动态工作流,模型可以选,也可以自带密钥。它的优势不在某一个 harness,而在和代码托管绑在一起的工作流。

Manus 把同类能力搬到了通用办公场景:Web、桌面 App、移动端都能用,擅长把一句话变成幻灯片、网站、视频和研究报告。它和 WorkBuddy 是一类的,区别是 Manus 不绑定某个办公套件。

Cursor 是 IDE 原生 Agent 的代表,但它的文档入口最近重定向到了别处,这次没能核到一手资料,就不硬写了,以官方为准。

把功能表摊开看,这些产品越来越像:计划模式、子 Agent、MCP、hooks、skills、沙箱、后台任务、GitHub 集成,几乎成了标配。真正拉开差距的是三件事:模型能不能换、入口铺得多宽、计费是订阅还是按量。第一件决定你有没有议价权,第二件决定你在哪干活都顺手,第三件决定月底账单长什么样。

## 模型服务这一层

Agent 只是壳,烧的是模型服务。买法大致五类,同一个模型可能几种渠道都有,差别在谁来运维、发票开给谁、数据落在哪。

| 渠道类型 | 代表 | 你买到的是什么 | 适合谁 |
|---|---|---|---|
| 官方直连 | Anthropic、OpenAI、Google、DeepSeek、Qwen、Kimi、xAI | 模型本身和最新能力 | 想用新模型、按量计费 |
| 云平台 | AWS Bedrock、Google Cloud / Gemini Enterprise | 合规、区域、审计、既有云合同 | 企业 |
| 聚合器 | OpenRouter | 一个接口几百个模型、fallback、BYOK | 评测、多模型产品 |
| 推理托管 | Together、Fireworks、Groq、Replicate、Modal | 吞吐、延迟、部署与托管 | 自建服务、大规模推理 |
| 国内一站式平台 | 火山方舟 | 豆包与第三方模型、Agent Plan 订阅 | 国内团队、一个账号跑多模型 |

同一批模型,怎么到你手里大致是这样:

```mermaid
flowchart LR
    M["模型公司<br/>Anthropic / OpenAI / Google<br/>DeepSeek / Qwen / Kimi / GLM"]
    M -->|"官方 API"| A["Agent<br/>Claude Code / Codex / opencode…"]
    M -->|"云平台"| B["Bedrock / Google Cloud<br/>企业账号与合规"]
    M -->|"聚合器"| C["OpenRouter<br/>一个接口多模型"]
    M -->|"推理托管"| D["Together / Fireworks / Groq"]
    M -->|"一站式平台"| E["火山方舟<br/>国产模型与 Agent Plan"]
    B --> A
    C --> A
    E --> A
```

### 官方直连

每家模型公司都有自己的 API。Anthropic 的 Claude 家族现在是 Fable、Opus、Sonnet、Haiku 四条线,API 按百万 token 计费,缓存和批处理另有价目。OpenAI 的主入口是 Responses API,文档的入门指引以 GPT-6.3 为例,GPT Sol 是另一条家族,老的 Assistants API 已经进了迁移名单。Google 把 Gemini 4 家族的多个型号和几代 Flash 放在 Gemini API 上,AI Studio 有免费额度,付费档带上下文缓存和五折的 Batch。DeepSeek 的 V4.1 Flash 刚更新到 V4.1-Flash-1214,文档和价格页一向写得直白;方舟上挂的是 V4.1-Flash-1017,版本号和官网最新快照不一样。阿里 Qwen、月之暗面 Kimi、智谱 GLM、xAI Grok 各有 API 与订阅入口。

### 国内的一站式平台:火山方舟

火山方舟是字节的一站式平台,主力是自家的 Doubao 系列:文本有 Doubao-Seed-Evolving 和 Seed-2.1-pro/turbo,视频有 Seedance,图像有 Seedream,另有语音合成、声音复刻和向量化模型。它同时也是多模型货架,Agent Plan 里能选 MiniMax-M4、GLM-5.4、DeepSeek-V4.1-Flash-1017、Kimi-K3.1-pro 等第三方模型。计费有三种并存的方式:Doubao-Seed-Evolving 按量是每百万输入 6 元起、输出 30 元起;每天可领单个模型最高 500 万免费 token;Agent Plan 则是订阅,分 Small、Medium、Large、Max,额度以"Agent 燃料值"计,Small 每月 20,000,后三档是 5 倍、12.5 倍、25 倍,Small 和 Medium 限时 9.9 元起。配套的方舟 CLI 能接 Claude Code、Cursor、TRAE,Agent Plan 也明说支持 Claude Code、Codex CLI、TRAE、OpenCode,以及 OpenClaw、Hermes Agent 这类通用 Agent。对国内用户,它解决的是网络和发票的问题,模型本身是不是最好另说。

### 云平台

AWS Bedrock 把各家的基础模型搬进 AWS 账号,IAM、区域、审计、私有网络都跟着 AWS 的安全体系走。OpenAI 自己的文档里就有 Amazon Bedrock 的接入指南,模型公司和云平台并不互斥。Google Cloud 那边,Gemini Enterprise 按席位卖:Standard/Plus 从每席每月 $30 起,也有席位费为 0、纯按量的档,标准席位每月带 $10 池化额度,Plus 是 $15。微软 Azure 上的同类服务也在这个位置,细节以各家文档为准。

选云平台的理由通常是合规、数据驻留、已有云合同和安全体系。省下的是运维和合规成本,模型本身的价格并不会更低。代价是上新可能慢半拍,能力也不一定和官方 API 齐平,用之前对一遍功能清单。

### 聚合器与推理托管

OpenRouter 是聚合器的代表:一个接口后面几百个模型,自动 fallback,按请求挑性价比最高的路由,支持自带密钥(BYOK),Business/Enterprise 还能指定 EU in-region 路由。文本之外,它也提供 embeddings、图像生成、TTS、STT、视频和 Batch 端点。适合做多模型评测,或者产品里需要"模型可替换"的时候。

Together、Fireworks、Groq、Replicate、Modal 这类公司卖的是推理托管:同一个开源模型,跑出什么吞吐、延迟、价格,取决于它们的算力和调度。它们不拥有模型品牌,拥有的是机队。

## 钱怎么算

计费只有两种形状:订阅和按量,外加两者混搭。

订阅按月固定收费,额度按 5 小时和每周滚动。Claude 这边核到的价格是:Pro 每月 $20(年付折合 $17),Max 分 $100 和 $200 两档,Team 标准席位每席每月 $20(年付)或 $25(月付),高级席位 $100/$125。用量上 Pro 是 1x,Max 5x,Ultra 没有 5 小时限制、每周额度 10x。ChatGPT 的 Go、Plus、Pro、Business、Enterprise 是按人头收费;Google 是免费档加 AI Pro/Ultra 两档订阅,企业侧另算。

按量计费按百万 token 算,输入、输出、缓存命中各不同价。Gemini 官方价格页上的文本模型,便宜的一档是每百万 token 输入 $0.75、输出 $3.75,贵的到 $7.20/$36,差近十倍。同一个 Agent 换个模型,账单能差一个量级,这不是运营技巧,是价目表本身。

混合计费也常见:ChatGPT Business 每个标准席位每月带 $20 的 API credits,高级席位 $100,整个 workspace 池化上限 $500,年付一次给一年。

### 国产与国内渠道

国产这几家的订阅结构差别比海外更大。GLM Coding Plan 从每月 $18 起,分 Lite、Pro、Max,额度按 5 小时和每周两道:5 小时分别是 2,000、12,000、28,000 credits,每周 10,000、60,000、140,000,非高峰时段按五折计,另有可加购的 Credits Pack。月之暗面把产品拆成三条线:Kimi 会员、Kimi Code、开放平台 API。API 只有按量计费,没有订阅;后两者是订阅产品,具体价格在 kimi.com 与 code.kimi.ai 上,以官网为准。火山方舟的 Agent Plan 分 Small、Medium、Large、Max 四档,Small 每月 20,000 燃料值,后三档 5x、12.5x、25x,Small 和 Medium 限时 9.9 元起。opencode 的 OpenCode Go 是每月 $10。
WorkBuddy 是积分制,价格分个人版和跨应用会员两条线(连续包月 7 折,连续包年 5.6 折):

| 套餐 | 每月积分 | 标价 |
|---|---:|---:|
| 体验版 | 500 | 免费 |
| 标准版 | 4,000 | ¥99(活动 ¥70) |
| 高级版 | 9,000 | ¥199(活动 ¥140) |
| 旗舰版 | 50,000 | ¥999 |
| Buddy One VIP | 50,000,跨应用共享 | ¥700(原价 ¥1399) |

积分是内部计价单位,不是 token 数,不同模型和工具扣多少分以官方计费页为准。Buddy One VIP 把 WorkBuddy 旗舰版、腾讯会议专业版、腾讯文档超级会员 Plus、ima 和腾讯网盘的额度放进同一个池子,带 1TB 共享存储,适合本来就在腾讯生态里办公的人。

我的建议很直接:个人先从订阅开始,因为你不知道自己一个月会用多少;跑满一个月,再看用量记录决定续订阅还是转 API。团队反过来,按量加云平台更可控,但一定先设预算上限和速率限制。一个失控的 Agent 跑一晚上,能烧掉一个月的席位费。

## 怎么选

```mermaid
flowchart TD
    A["主要拿它做什么?"] -->|"写代码,个人"| B["先订一家,跑一个月"]
    A -->|"团队,要合规"| C["云平台 + 企业席位"]
    A -->|"做产品或评测"| D["官方 API 或聚合器"]
    B --> E["看 harness 是否顺手"]
    C --> F["看区域、驻留、审计"]
    D --> G["先用 OpenRouter 横评"]
    E --> H["按实际用量决定续订还是转按量"]
    G --> I["锁定模型后再直连"]
```

个人写代码,最贵的一步其实是试错时间,不是 token。先订一家,把日常任务跑一遍,一个月后再判断。

团队要合规,关键字段是数据驻留区域、审计日志、SSO 和权限。这些只有云平台和企业档给得全,价格反而是次要的。

做产品或做评测时,别一上来就直连某一家。先用聚合器横向跑同一批 prompt,拿到差异后再锁定模型直连,能省掉大量反复改代码的时间。

## 几个容易踩的坑

- **订阅不是无限量**。5 小时和每周两道限额,不同档差 1x、5x、10x,长任务跑到一半被限速是常态;免费额度的配额还按周刷新,容量紧张时更低。把大活拆小,或者提前看额度。
- **`latest` 别名会漂移**。聚合器上的 `~openai/gpt-sol-latest` 今天指向 A,明天可能指向 B。生产环境写固定版本号。
- **Agent 能换模型,不等于效果等价**。harness 的提示词、工具定义都是对着特定模型调过的,同一个模型换到别家壳里,表现可能差一截。
- **区域与账号类型会挡人**。Gemini Enterprise 里的第三方模型要管理员显式开启;Antigravity 的个人订阅要求个人 Google 账号,公司的 Workspace 账号得走 Gemini Enterprise 或自己的 Google Cloud 项目。
- **模型套餐和 Agent 订阅可能是两笔账**。用 GLM Coding Plan 或方舟 Agent Plan 在 Claude Code 里跑,通常只需要模型套餐;再叠加一份 Agent 订阅,很容易为同一份能力付两遍钱。先看清账单开给谁。

## 总结

这一层市场的形态已经定了:模型能力在收敛,差异被挤到 harness 和分销上。选 Agent,其实是选一整套工作方式:它在哪几个界面出现、能不能换模型、配置跟着谁走。选模型服务,是选账单和数据落在哪。把这两件事分开看,大部分的"哪家强"之争会自动消解。

价格和产品线变得很快,本文核到的数字以 2026 年 12 月的官方页面为准,下单前再对一遍。
