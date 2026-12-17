---
title: "Agent、模型、模型服务:钱花在哪一层"
description: 把编程 Agent(命令行与桌面)、模型和模型服务拆成三层来比:哪家的 harness 好用、模型从哪儿买、订阅与按量各适合谁,外加限速和中国大陆的可用性。
summary: 模型、模型服务、Agent 是三层东西,混着谈只会得出半对半错的结论。2026 年底的编程 Agent(命令行与桌面)和各渠道放在一起对照,价格集中列在后面,另单独讲了限速、额度、速度,以及中国大陆能不能用、账号会不会被封。
category: AI工具
tags: [AI Agent, 大模型, API, 云计算, 编程工具]
recommend: false
date: 2026-12-14
---

# Agent、模型、模型服务:钱花在哪一层

## 前言

讨论的重心变了。前两年大家比的是"哪个模型强",现在比的是"哪家的 Agent 好用"。

这两件事不在同一个层面上。模型是发电厂,Agent 是把电接到你桌上的线路和开关,模型服务是你买电的方式:包月、按度,或者从转售商手里批发。混在一起谈,很容易得出"Claude 比 GPT 强""订阅比 API 划算"这类半对半错的结论。

接下来先把层次拆开,再看每一层在 2026 年底的样子。价格集中列在后面,限速和中国大陆的可用性各有一节。

## 三层,不是一回事

![三层结构：模型、模型服务、Agent，以及分销层](/posts/各家Agent与云端模型服务对比/three-layers.svg)

- **模型**:决定能力上限,包括权重(训练出来的那套参数)、训练方法、上下文长度(一次能读进多少内容)。
- **模型服务**:决定你怎么用它。谁把模型跑起来、按什么计费、带不带缓存和批处理、数据存在哪个区域、能不能微调,都归这一层。
- **Agent**(智能体):决定模型能看见什么、能动手做什么。读写文件、执行命令、调用 MCP 工具、启动 Subagent、权限确认和沙箱,都是它的事。

同一个人说"我在用 Claude",可能指订阅了 claude.ai,可能在 Claude Code 里敲命令,也可能在调 Anthropic 的 API(应用程序接口,让别的程序直接调用模型)。三者的账单和能做的事完全不同。

再往外还有两层分销。云平台(AWS Bedrock、Google Cloud)把模型打包进企业已经在用的云账号。聚合器(OpenRouter)把几百个模型塞进同一个接口,换模型往往只改一个名字。

## 模型这一层

这一层是能力上限,也最难比较。模型能干成什么,取决于它见过什么、上下文能装多长、能不能看图听音(模态),以及思考要花多久。

型号名字通常分三段:家族名(Claude、Gemini)、代数(Sonnet 5.5、GPT-6.3),以及后缀(Pro、Flash、Mini、Turbo)。后缀一般对应速度和价格的分档:同一个家族里,Flash 偏快偏便宜,Pro 偏强偏贵。带日期的名字(V4.1-Flash-1214)则把某个时刻的权重固定下来。

同一个名字,在不同渠道不一定对应同一件东西。方舟上的 DeepSeek 版本就和官网不同步。上下文长度、是否开启推理模式,也可能因渠道而异。

对选型影响最大的几个维度:能力、上下文长度、模态、速度、价格,以及是否开放权重。开放权重(模型参数可以下载、自己部署)尤其关键。Qwen 以 Apache-2.0 开源,可以自托管;闭源模型只能走官方或授权渠道。这决定了你能不能换 provider(模型供应方),也决定了数据能不能留在自己机器上。

各厂商在售的家族很多,完整名单放在附录。

真正稳定的差别在下面两层:Agent 决定你能完成什么,服务渠道决定你花多少钱、数据落在哪里。

## Agent 这一层

下面按入口分:命令行与桌面一类的编程 Agent、以云端异步为主的自主 Agent、办公型桌面 Agent。IDE 原生的产品(如 Cursor)这次只核到很少的材料,见下文。

拆开看,Agent 是模型、工具、权限与沙箱、上下文循环的组合。harness(骨架)就是这套组合的具体实现方式。同一个模型换一套 harness,结果可能差很多。

| 产品 | 厂商 | 主要形态 | 模型 | 计费入口 |
|---|---|---|---|---|
| Claude Code | Anthropic | 终端、VS Code/JetBrains、桌面 App、Web | Claude,终端与 IDE 也可接第三方 | Claude 订阅 / Console |
| Codex | OpenAI | 终端、IDE 扩展、ChatGPT 桌面 App、云端任务 | GPT 系列 | ChatGPT 计划 / API |
| Antigravity(含 CLI) | Google | App、CLI、IDE 扩展、SDK | Gemini 4,含合作模型 | 免费档 / AI Pro·Ultra / 企业 |
| Grok Build | xAI | 桌面 Agents Window、终端 | Grok | grok.com 套餐 |
| Qwen Code | 阿里 | 终端、桌面、Web、编辑器、聊天 | Qwen,也接别家协议与本地模型 | Qwen 订阅 / API key |
| Kimi Code CLI | 月之暗面 | 终端 TUI、浏览器、远程控制 | Kimi,也可配别家 | Kimi Code 订阅 / API |
| opencode | anomalyco,开源 MIT | 终端 TUI、桌面 App(beta)、Web | 任意 provider | OpenCode Go、Console 或 API |
| GLM(Z.ai) | 智谱 | ZCode,及 20 多个工具的插件式接入 | GLM-5.4、5.3、5.3-Flash | GLM Coding Plan |
| WorkBuddy | 腾讯云 CodeBuddy 团队 | 桌面 App、移动端、云端沙箱 | 多模型(Kimi、MiniMax、GLM、DeepSeek、混元等) | 积分订阅 / 企业版 |
| Devin | Cognition | Web 工作台、嵌入 IDE、终端 CLI、Slack | 自家路由 | 个人 / 团队订阅,按量 |
| GitHub Copilot | GitHub / 微软 | CLI、桌面 App、IDE、GitHub.com 与移动端 | 多模型,可自带密钥 | Copilot 订阅,含 AI credits |
| Manus | Manus AI | Web、桌面 App、移动端 | 多模型 | 订阅(个人 / 团队) |

### Claude Code

Claude Code 是这个形态最早的样板之一,现在已经覆盖终端、VS Code、JetBrains、桌面应用和 Web 五个入口。五处接的是同一个引擎,仓库里的 CLAUDE.md、设置和 MCP 配置在哪儿都生效。

它的厚度在 harness:skills 把可复用的流程打包,hooks 在动作前后运行脚本,subagent 把任务拆给并行的子执行者。再往外还有 Agent SDK(一套让开发者复用它的工具和权限模型的开发包)。终端、VS Code 和 JetBrains 里也能接第三方模型服务商,不过最顺的体验还是配 Claude。

### Codex

Codex 是产品和平台的组合:既在 ChatGPT 的计划里,也在 API 里。底下还有一套 Agents API,负责沙箱、会话、工具和追踪。

想自己搭 Agent,不必从零写会话管理和隔离环境。代价是整个工作流被推向 OpenAI 的托管环境。用它的团队通常已经有 ChatGPT 的席位,顺手就用了。

### Antigravity(Google)

Google 今年做了一次容易被忽略的调整。老的 Gemini CLI 收缩成面向 Gemini Code Assist 企业许可的工具,官方明说它不为 Gemini 4 系列调优。免费用户和 AI Pro/Ultra 订阅者的个人入口,在 6 月迁到了 Antigravity。

现在 Antigravity 这个名字下面挂着 App、CLI、IDE 扩展和 SDK。合作模型里还列着 Claude Sonnet 5.5 和 Opus 5.5。

### Grok Build

Grok Build 是 xAI 的编程 Agent。桌面端叫 Agents Window,终端里是 `grok` 命令,支持 headless(无人值守)运行,也给编辑器提供 ACP 协议(编辑器与 Agent 之间的通信协议)。

Plan 模式、Find Issues 逐行审查、worktree、Subagent、后台 Agent 它都有,功能表和别家高度重合。生态还在建设,模型和入口都由 grok.com 提供。

### Qwen Code

Qwen Code 是这批里模型自由度最大的一家。它以 Apache-2.0 开源,OpenAI、Anthropic、Gemini、Qwen 四种 API 协议都接,也能指向 Ollama 或 vLLM 运行本地模型。

形态从终端一直延伸到桌面、Web、VS Code/Zed/JetBrains,甚至钉钉、微信、飞书这类聊天入口,并给出 TS、Python、Java 三套 SDK(软件开发工具包)。国内团队看重它,主要因为外壳可以自己改、模型可以自己换。

### Kimi Code CLI

Kimi 这边,老的 Python 版 Kimi CLI 已经归档,官方让它下线。新的叫 Kimi Code CLI,是 TypeScript 写的终端 TUI(全屏终端界面),另有浏览器界面和远程控制。

登录可以走 Kimi Code 的 OAuth(浏览器授权登录),也可以用开放平台的 API key(调用接口的密钥)。想接入 Anthropic、OpenAI、Google 的模型,改 `~/.kimi-code/config.toml` 即可。

### opencode

opencode 走纯开源路线。MIT 协议,终端 TUI、桌面 App(beta)和 Web 三种形态,内置 build、plan 两个 Agent 加一个 general Subagent。

它自己不押注模型。`/connect` 接入几十家 provider,也能连本地模型。官方另有 OpenCode Console 和 OpenCode Go 订阅。

### GLM(ZCode)

GLM 的位置又不同。智谱卖的是模型额度和一整套编码套餐,Agent 由用户自己选。

GLM Coding Plan 覆盖 GLM-5.4、5.3、5.3-Flash。官方列出的可用工具包括 ZCode、Claude Code、Codex、OpenCode、Cline、OpenClaw 等 20 多个。ZCode 是它自己的入口,但不是唯一选择。

### WorkBuddy

WorkBuddy 是腾讯云 CodeBuddy 团队的桌面 Agent 工作台,2026 年 3 月 9 日公测。它和偏开发的 CodeBuddy 共用底座,自己面向办公。

入口在 Windows/macOS 客户端、移动端和云端沙箱,不在终端。本地模式直接读文件,云端沙箱部署在腾讯云机房。Craft、Plan、Ask 三种模式分别对应直接执行、先出方案、只谈不动手。

模型可以组合,内置 Kimi、MiniMax、GLM、DeepSeek、混元等,也支持填自己的 API key。Skills 兼容 OpenClaw 生态,MCP(模型调用外部工具的协议)可以挂外部工具,企业微信、腾讯文档、腾讯会议是原生集成。它和前面的编程 Agent 最大的不同在交付物:Claude Code 这类交的是代码改动,WorkBuddy 交的是 PPT、Excel、报表、网页。

### Manus

Manus 把同类能力扩到通用办公场景。Web、桌面 App、移动端都能用,一句话就能生成幻灯片、网站、视频和研究报告。它和 WorkBuddy 同类,只是不绑定某个办公套件。

### Devin

Devin 走另一条路。它把自己定位成"能干三小时活"的自主软件工程师。主界面是云端 Web 工作台,里面带 shell、IDE 和浏览器,它干活时你可以随时接管。终端另有 Devin CLI,长任务用 `/handoff` 交回云端。

它提供的是并行清理积压任务,不是逐行结对。

### GitHub Copilot

GitHub Copilot 的入口最多:CLI、桌面 App、各家 IDE、GitHub.com 和移动端都有,外加 PR 审查、定时自动化、动态工作流。模型可以选择,也可以自带密钥。

它真正占住的位置,是和代码托管绑在一起的那套工作流。单个 harness 反而次要。

### Cursor

Cursor 是 IDE 原生 Agent 的代表。可它的文档入口最近重定向到了别处,这次没核到一手资料,细节以官方为准。

### 放在一起看

把这些产品摆在一起,功能表已经很像了。计划模式、Subagent、MCP、hooks、skills、沙箱、后台任务、GitHub 集成,几乎人人都有。

选择时真正影响体验的是:模型能不能换、入口覆盖多宽、费用怎么算。模型能换,你就有议价权;入口多,换设备不必换工具;计费方式直接决定月底账单长什么样。

## 模型服务这一层

![模型服务的五类渠道对比](/posts/各家Agent与云端模型服务对比/service-channels.svg)

Agent 只是外壳,真正消耗的是模型服务。购买方式大致五类,同一个模型可能几种渠道都有,差别在谁来运维、发票开给谁、数据落在哪里。

| 渠道类型 | 代表 | 你买到的是什么 | 适合谁 |
|---|---|---|---|
| 官方直连 | Anthropic、OpenAI、Google、DeepSeek、Qwen、Kimi、xAI | 模型本身和最新能力 | 想用新模型、按量计费 |
| 云平台 | AWS Bedrock、Google Cloud / Gemini Enterprise | 合规、区域、审计、既有云合同 | 企业 |
| 聚合器 | OpenRouter | 一个接口几百个模型、fallback、BYOK | 评测、多模型产品 |
| 推理托管 | Together、Fireworks、Groq、Replicate、Modal | 吞吐、延迟、部署与托管 | 自建服务、大规模推理 |
| 国内一站式平台 | 火山方舟 | 豆包与第三方模型、Agent Plan 订阅 | 国内团队、一个账号运行多模型 |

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

每家模型公司都有自己的 API。Anthropic 的 API 按百万 token 计费(token 是模型读写的最小计费单位),缓存和批处理另有价目。OpenAI 的主入口是 Responses API,老的 Assistants API 已经进了迁移名单。

Google 的 Gemini API 带上下文缓存和 Batch(批量接口)。DeepSeek 的文档和价格页一向写得直白,版本需要留意:官网最新是 V4.1-Flash-1214,方舟上提供的还是 V4.1-Flash-1017。阿里 Qwen、月之暗面 Kimi、智谱 GLM、xAI Grok 各有 API 与订阅入口。

### 国内的一站式平台:火山方舟

火山方舟是字节的一站式平台,主力是自家的 Doubao 系列。文本有 Doubao-Seed-Evolving 和 Seed-2.1-pro/turbo,视频有 Seedance,图像有 Seedream,另有语音合成、声音复刻和向量化模型。

它同时也是多模型货架。Agent Plan 里可以选 MiniMax-M4、GLM-5.4、DeepSeek-V4.1-Flash-1017、Kimi-K3.1-pro 等第三方模型。计费有按量、每日免费 token 和 Agent Plan 订阅三种,数字见后面的价格表。

配套的方舟 CLI 可以接入 Claude Code、Cursor、TRAE。Agent Plan 也明确支持 Claude Code、Codex CLI、TRAE、OpenCode,以及 OpenClaw、Hermes Agent 这类通用 Agent。对国内用户,它解决的是网络和发票的问题。模型本身是不是最好,另说。

### 云平台

AWS Bedrock 把各家的基础模型搬进 AWS 账号。IAM(账号与权限体系)、区域、审计、私有网络都跟着 AWS 的安全体系走。

OpenAI 自己的文档里就有 Amazon Bedrock 的接入指南,模型公司和云平台并不互斥。Google Cloud 那边,Gemini Enterprise 按席位(一个用户一个授权位)销售,也有席位费为 0、纯按量的档。微软 Azure 上的同类服务也在这个位置,细节以各家文档为准。

选云平台的理由通常是合规、数据驻留(数据存在哪个国家或区域)、已有云合同和安全体系。省下的是运维和合规成本,模型本身的价格并不会更低。代价是上新可能慢半拍,能力也不一定和官方 API 齐平,用之前核对一遍功能清单。

### 聚合器与推理托管

OpenRouter 是聚合器的代表。一个接口后面几百个模型,自动 fallback(一个模型失败就换下一个),按请求选性价比最高的路由,支持自带密钥(BYOK),Business/Enterprise 还能指定 EU in-region 路由(数据留在欧盟区域内)。

文本之外,它也提供 embeddings(向量化)、图像生成、TTS(文字转语音)、STT(语音转文字)、视频和 Batch 端点。做多模型评测,或者产品里需要随时换模型,它是最省事的一层。

Together、Fireworks、Groq、Replicate、Modal 这类公司提供的是推理托管:同一个开源模型,吞吐、延迟、价格取决于它们的算力和调度。它们不拥有模型品牌,拥有的是机队。

## 钱怎么算

![订阅、按量与混合计费对比](/posts/各家Agent与云端模型服务对比/billing-models.svg)

钱大致花在两个地方:按月买一个额度包,或者按实际用量付费。很多产品把两者混在一起。

订阅按月固定收费,额度按 5 小时和每周滚动,用不完不结转。账单好预测,代价是额度上限握在厂商手里。

按量计费按百万 token 算,输入、输出、缓存命中各不同价。同一份工作换个模型,账单能差一个量级。这是价目表本身决定的,和运营无关。

混合计费也常见:订阅里带一定额度的 API credits(可抵扣用量的余额),超出再按量。

具体价目、WorkBuddy 积分和限速规则放在附录。

我的建议很直接。个人先从订阅开始,因为你不知道自己一个月会用多少。用满一个月,再看用量记录决定续订阅还是转 API。团队反过来,按量加云平台更可控,但一定先设预算上限和速率限制。一个失控的 Agent 跑一晚上,能吃掉一个月的席位费。

## 限速、额度和速度

限速的数字和你感受到的快慢,不是一回事。

厂商通常设三道限制:每分钟请求数(RPM)、每分钟 token 数(TPM)、每天的 token 数或请求数(TPD/RPD),有的还按并发连接数算。这些是上限,不是保证。实际每秒生成多少 token,还取决于模型大小、当时的负载、你所在的区域和账号档位。

各渠道的具体规则见附录。

OpenAI 的限速在控制台按项目和档位显示,具体数字以控制台为准。

订阅型 Agent 更不透明。你买到的是额度倍数,比如 Claude 的 1x、5x、10x,不是每秒 token 数。排队、模型切换、高峰期都会影响手感。Anthropic 还为部分模型提供了 fast mode,单独一套限速,算是对速度需求的官方回应。

想比速度,不要只看 TPM。在同一段 prompt 上量两个数:首 token 延迟(从发请求到第一个字出来),和每秒输出 token。官网一般只公布限速,不公布 tok/s,第三方测速也只代表它测的那个模型和渠道。

## 中国大陆的情况

![中国大陆可用性一览](/posts/各家Agent与云端模型服务对比/china-availability.svg)

这是不能避免的一层。很多模型服务在大陆根本不在服务范围内,谈不上慢。

Anthropic 的支持地区政策 2026 年 11 月 12 日生效,名单里没有中国大陆。政策不只管你人在哪:实体注册在大陆,或者被大陆实体控股,也一样算不支持。台湾在名单里,香港和澳门不在。

OpenAI 的帮助中心同样没把中国大陆列进支持名单。原文写得很直接:在名单之外访问或提供访问,账号可能被封锁或停用。

Google 的情况分产品。Gemini Web 应用的支持列表里,中国大陆一条写的是"仅限 Workspace"。个人 Google 账号不在其中,工作账号要看 Workspace 版本。移动应用的名单另算,以官方页面为准。

封号的问题出在政策上,技术手段改不了。OpenAI 明说可能封锁或停用账号,Anthropic 则把越区使用列为不支持。用第三方转售或代充,改变不了官方名单。

国内几家是另一回事。阿里 Qwen、月之暗面 Kimi、智谱 GLM、DeepSeek、字节方舟、腾讯 WorkBuddy、MiniMax 本来就在大陆运营,网络、支付、发票都不用绕道。代价是模型和产品线受国内监管,有些能力(比如某些联网或生成内容)会被限制,以各家条款为准。

海外订阅的支付是另一个问题。多数需要海外信用卡,大陆发行的卡能不能通过取决于卡和商户,以结账页为准。支付成功也不等于地区合规。

GitHub Copilot 在大陆的可用性以 GitHub 文档为准。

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

团队要合规,关键字段是数据驻留区域、审计日志、SSO(单点登录)和权限。这些只有云平台和企业档给得全,价格反而是次要的。

做产品或做评测时,别一上来就直连某一家。先用聚合器横跑同一批 prompt,拿到差异后再锁定模型直连,能省掉大量反复改代码的时间。

## 实际会遇到的问题

- 订阅不是无限量。5 小时和每周两道限额,不同档差 1x、5x、10x,长任务跑到一半被限速是常态;免费额度的配额还按周刷新,容量紧张时更低。把大活拆小,或者提前看额度。
- `latest` 别名会漂移。聚合器上的 `~openai/gpt-sol-latest` 今天指向 A,明天可能指向 B。生产环境写固定版本号。
- Agent 能换模型,不等于效果等价。harness 的提示词、工具定义都是对着特定模型调过的,同一个模型换到别家壳里,表现可能差一截。
- 区域与账号类型会挡人。Gemini Enterprise 里的第三方模型要管理员显式开启;Antigravity 的个人订阅要求个人 Google 账号,公司的 Workspace 账号得走 Gemini Enterprise 或自己的 Google Cloud 项目。大陆的可用性见上一节。
- 模型套餐和 Agent 订阅可能是两笔账。用 GLM Coding Plan 或方舟 Agent Plan 在 Claude Code 里跑,通常只需要模型套餐;再叠一份 Agent 订阅,很容易为同一份能力付两遍钱。先看清账单开给谁。

## 总结

这一层市场的形态已经定了:模型能力在收敛,差异被挤到 harness 和分销上。

选 Agent,其实是选一整套工作方式:它在哪几个界面出现、能不能换模型、配置跟着谁走。选模型服务,是选账单和数据落在哪。把这两件事分开看,大部分"哪家强"之争会自动消解。

价格和产品线变得很快,下单前再对一遍。

## 附录:明细数据

价格和限速都是 2026 年 12 月从各官网核到的。产品线变化很快,下单前再核对一遍。

### 模型家族

| 厂商 | 2026 年底在售的家族 |
|---|---|
| Anthropic | Claude:Fable、Opus、Sonnet、Haiku |
| OpenAI | GPT-6.3,以及另一条 GPT Sol 家族 |
| Google | Gemini 4 的多个型号,外加几代 Flash |
| DeepSeek | V4.1 Flash |
| 阿里 | Qwen |
| 月之暗面 | Kimi |
| 智谱 | GLM-5.4、5.3、5.3-Flash |
| xAI | Grok |
| 字节 | Doubao-Seed-Evolving、Seed-2.1(文本),Seedance(视频),Seedream(图像) |
| MiniMax | MiniMax-M4 |

### 订阅价格

| 产品 | 档位 | 价格 |
|---|---|---|
| Claude | Pro | $20/月,年付折合 $17 |
| Claude | Max / Ultra | $100 / $200/月 |
| Claude | Team 席位 | 标准 $20(年付)/$25(月付),高级 $100/$125 |
| Claude | 额度倍数 | Pro 1x,Max 5x,Ultra 每周 10x,已验证账号无 5 小时限制 |
| ChatGPT | Go / Plus / Pro / Business / Enterprise | 按人头收费,具体以官网为准 |
| ChatGPT Business | 席位 | 标准席每月带 $20 API credits,高级席 $100,workspace 池化上限 $500,年付一次给一年 |
| Antigravity | 免费 / AI Pro / AI Ultra | 免费档给 Gemini 4 Hydrogen,Pro/Ultra 解锁更多模型 |
| Gemini Enterprise | Standard / Plus | 每席 $30/月起,标准席每月带 $10 池化额度,Plus $15;另有席位费为 0、纯按量的档 |
| opencode | OpenCode Go | $10/月 |
| GLM Coding Plan | Lite / Pro / Max | $18/月起;5 小时 2,000 / 12,000 / 28,000 credits,每周 10,000 / 60,000 / 140,000;非高峰五折,可加购 Credits Pack |
| Kimi | 会员 / Kimi Code | Kimi Code 分 Plus / Pro / Max / Ultra:月付 $19 / $39 / $99 / $199,年付折合 $15 / $31 / $79 / $159;会员价格以 kimi.com 与 code.kimi.ai 为准 |
| 火山方舟 | Agent Plan Small / Medium / Large / Max | Small 每月 20,000 燃料值,后三档 5x / 12.5x / 25x;Small 与 Medium 限时 9.9 元起 |
| Grok Build、Devin、GitHub Copilot、Manus | 个人 / 团队 | 订阅为主,未核到固定价目,以官网为准 |

### 按量价格

| 渠道 | 价格 |
|---|---|
| Gemini API 文本模型 | 每百万 token 输入 $0.75、输出 $3.75 起(如 Gemini 4 Hydrogen),贵的到 $7.20/$36(如 Gemini 4 Argon,2026-12-15 起 API 转至 Gemini 4 Carbon 计费);AI Studio 有免费额度,付费档 Batch 五折,具体以官方价目表为准 |
| 火山方舟 Doubao-Seed-Evolving | 每百万 token 输入 6 元起、输出 30 元起;每天可领单模型最高 500 万免费 token |
| Kimi 开放平台 API | 只有按量计费,没有订阅 |
| 其他官方 API | Anthropic 按百万 token 计,缓存与批处理另有价目;其余各家以官网价目为准 |

### WorkBuddy 积分

WorkBuddy 国际站的个人版是积分制,按美元标价(不含税),基础积分加每月赠送积分,另有每日签到:

| 套餐 | 每月积分 | 标价 |
|---|---:|---:|
| Free | 100 | 免费 |
| Pro | 1,000 + 赠送 1,000 | $20/月;连续包月 $10,$96/年 |
| Pro+ | 2,500 + 赠送 3,000 | $50/月;连续包月 $25,$240/年 |
| Ultra | 10,000 + 赠送 15,000 | $200/月;连续包月 $100,$960/年 |
| 加购积分 | 100 / 250 / 500 / 1,000 / 3,000 | $2 / $5 / $10 / $20 / $50,一个月有效 |

国内站是另一套人民币套餐,连续包月 7 折、连续包年 5.6 折:

| 套餐 | 每月积分 | 标价 |
|---|---:|---:|
| 体验版 | 500 | 免费 |
| 标准版 | 4,000 | ¥99(活动 ¥70) |
| 高级版 | 9,000 | ¥199(活动 ¥140) |
| 旗舰版 | 50,000 | ¥999 |
| Buddy One VIP | 50,000,跨应用共享 | ¥700(原价 ¥1399) |

Buddy One VIP 把 WorkBuddy 旗舰版、腾讯会议专业版、腾讯文档超级会员 Plus、ima 和腾讯网盘的额度放进同一个池子,带 1TB 共享存储。适合本来就在腾讯生态里办公的人。

积分是内部计价单位,不是 token 数。不同模型和工具扣多少分,以官方计费页为准。Free 档只能用部分模型,不含 GPT/Gemini/Grok 系列。

腾讯的国际站与国内站分开维护,价格以腾讯官方计费页为准,下单前看清站点。

### 限速规则

| 渠道 | 限什么 | 核到的规则 |
|---|---|---|
| Anthropic API | RPM、输入 TPM、输出 TPM,按模型分档 | Start / Build / Scale 三档,月度消费上限分别是 $500 / $1,000 / $200,000;缓存命中的输入不计入输入 TPM;用 token bucket,另有 ramp limit 防突增 |
| Gemini API | RPM、TPM、RPD,按项目和模型 | 免费档到 Tier 3 逐级放宽;每日额度按太平洋时间零点重置;另有 10 分钟滚动的消费上限,按档位从 $10 到 $200 |
| DeepSeek | 并发数 | flash 2,500、v4-pro 500,按账号算;超额返回 429;提额免费,可申请 |
| Kimi 开放平台 | 并发、RPM、TPM、TPD | 按累计充值分档;联网搜索 QPS 单独计算;异常行为触发风控限速后不能解除 |
| 智谱 GLM | 并发数 | 按模型和权益等级;Coding Plan 按套餐,官方建议 Lite 单项目、Pro 一两个、Max 两个以上;低峰动态提升 |
| 火山方舟 | RPM、TPM、TPD、并发 | 每个模型独立;默认配额和当前配额可通过 API 查询;可申请提额 |
| OpenRouter | 免费模型请求数、每 IP 突发、credits | 免费模型有每日请求上限;多开账号或 key 不提高额度,容量按全局治理 |

表里的 token bucket 是限速的常见做法:额度像一只桶,请求从桶里取 token,取空了就排队。ramp limit 是对流量爬升速度的额外限制。
