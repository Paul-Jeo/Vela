<h1 align="center">
  <a href="https://github.com/Paul-Jeo/Vela"><img src="./assets/icon.svg" alt="Vela" width="56" valign="middle" /></a>&nbsp; Vela
</h1>

<p align="center">
  <strong>ACRM — 为全球外贸而生的 AI-Native 全流程智能体操作系统</strong><br />
  <sub>从「内容选题 → 投流诊断 → 主动获客 → 多渠道译聊 → AI-Native CRM → 六语五联单」，让 Agent 跑通外贸 0→1→100 完整商业闭环</sub>
</p>

<p align="center">
  <a href="https://github.com/Paul-Jeo/Vela"><img src="https://img.shields.io/github/stars/Paul-Jeo/Vela?style=flat&amp;label=%E2%98%85&amp;color=0f172a" alt="GitHub stars" /></a>
  <a href="https://github.com/Paul-Jeo/Vela/releases/latest"><img src="https://img.shields.io/github/v/release/Paul-Jeo/Vela?style=flat&amp;color=2563eb" alt="Latest release" /></a>
  <a href="https://github.com/Paul-Jeo/Vela/releases"><img src="https://img.shields.io/github/downloads/Paul-Jeo/Vela/total?style=flat&amp;color=16a34a" alt="Downloads" /></a>
  <img src="https://img.shields.io/badge/Category-ACRM%20(Agent--Driven%20CRM)-7c3aed?style=flat" alt="Category: ACRM" />
  <img src="https://img.shields.io/badge/Foundation-AI--Native-0ea5e9?style=flat" alt="Foundation: AI-Native" />
  <img src="https://img.shields.io/badge/macOS%20%7C%20Windows-334155?style=flat" alt="macOS | Windows" />
</p>

<p align="center">
  <sub><strong>中文</strong> · <a href="./docs/readme/README.en.md">English</a></sub>
</p>

<h3 align="center">
  <a href="https://github.com/Paul-Jeo/Vela/releases/latest"><ins>下载桌面端体验</ins></a>
  &nbsp;·&nbsp;
  <a href="./docs/what-is-acrm.md"><ins>什么是 ACRM →</ins></a>
  &nbsp;·&nbsp;
  <a href="#0--1--100-端到端外贸全流程蓝图"><ins>0→1→100 全流程蓝图</ins></a>
  &nbsp;·&nbsp;
  <a href="#演进路线图roadmap"><ins>演进路线图</ins></a>
  &nbsp;·&nbsp;
  <a href="#为什么这套-ai-native-底座能长出无限外贸工作流"><ins>开放 Skills 与架构</ins></a>
</h3>

<p align="center">
  <img src="./assets/vela-acrm-flywheel.svg" alt="Vela · ACRM 外贸全生命周期自进化飞轮（0 → 1 → 100）" width="100%" />
</p>

---

## 为什么是 ACRM？为什么「传统 SaaS 派做 AI」走不到终局？

今天市面上的外贸 AI 工具，绝大多数仍然是 **传统 SaaS 厂商在旧表单壳子上外挂 AI 按钮**——底座还是固定的表单与割裂的菜单，AI 只能帮你写段开发信、翻段话术，既进不去你的浏览器后台诊断投流，也打不通从流量获客到成单交付的整条链路。

> [!IMPORTANT]
> **Vela 从第一行代码起就是 AI-Native 底座。**
> 我们定义并落地 **ACRM（Agent-Driven CRM）** 新范式：底层不是死板的 SaaS 表单，而是 **多 Agent 运行时 + 可控智能体浏览器（Vela Browser）+ 开放外贸 Skills + 本地业务数据引擎**。因此，从今天的「找客 / 译聊 / CRM / 五联单」，到明天的「浏览器自动化分析投流、追踪社媒做爆款选题、多渠道自主协同」，所有能力都长在同一棵 AI-Native 树上，共享同一份真实商机数据。

| 对比维度 | 传统外贸 SaaS | SaaS 派做 AI（外挂 Copilot） | **Vela · ACRM（AI-Native 底座）** |
| :--- | :--- | :--- | :--- |
| **架构基因** | 人填表、人点按钮、人搬运数据 | 旧 SaaS 表单 + 大模型聊天侧栏 / 写信按钮 | **Agent-First 运行时**：原生宿主多模型 Agent + 智能体浏览器 + MCP + Skills |
| **全流程边界** | 只管 CRM 或只管单证，上下游彻底割裂 | 单点生成文案，业务员仍要在 5 个软件间复制粘贴 | **0→1→100 端到端闭环**：规划并贯通「选题 → 投流 → 获客 → 译聊 → CRM → 五联单」 |
| **跨平台延展力** | 等官方接 API，永远慢半拍且受限 | 被锁在固定 SaaS 菜单里，无法跨站执行 | **浏览器自动化 + 开放 Skill 积木**：天然可延伸至 Meta/Google 投流分析、社媒选题、查船期等跨站动作 |
| **结果交付方式** | 手工逐项录入与核对 | 吐一段文本，靠人手动粘回表单 | **结果直达业务页**：自动落进客户档案（一键撤销）、订单草稿与原聊天框，仅外发与导出由人拍板 |
| **模型与数据主权** | 数据锁在云端 SaaS | 强绑平台高价 AI 套餐，按席位/字数收费 | **Bring Your Own Agent + 本地优先**：直连你自己的 Codex / Antigravity / Claude Code / DeepSeek / GLM / Kimi |

---

## 0 → 1 → 100 端到端外贸全流程蓝图

我们坚持 **「规划透明、落地诚实」**：以下清晰区分 `v1.1.0` **已上线（Live）**与基于同一底座演进的**规划中（Roadmap）**环节。

<table>
<tr>
<td width="50%" valign="top">

### STAGE 00 · 内容洞察与爆款选题 ![Roadmap](https://img.shields.io/badge/Roadmap-规划中-7c3aed?style=flat-square)

- **海外社媒趋势巡检**：借助 Vela Browser 自动化追踪 Facebook / TikTok / YouTube / LinkedIn 行业标杆账号与高互动评论区，提取买家真实痛点。
- **从成交反推选题库**：结合 CRM 中高频询盘问题与产品核心卖点，自动产出差异化选题、多语种短视频脚本与社媒内容日历。
- **工厂/品牌知识库对齐**：紧扣企业真实产能、授权认证与实拍素材，告别假大空的通用 AI 文案。

</td>
<td width="50%" valign="top">

### STAGE 01 · 浏览器自动化投流诊断 ![Roadmap](https://img.shields.io/badge/Roadmap-规划中-7c3aed?style=flat-square)

- **无 API 束缚的投流巡检**：依托 Vela Browser 持久登录态直读 Meta Ads / Google Ads 广告后台，自动输出多市场消耗、CPL、CTR 与版位诊断。
- **打通「投流 ↔ CRM」断层**：将后端 CRM 的真实客户分级（A/B 级真经销商 vs 廉价冷表）反哺回前端广告系列，识别真正带来大单的素材与受众。
- **策略建议 + 人工拍板**：Agent 给出预算调整、止损与新素材测试方案，真金白银的后台改动坚持由人确认。

</td>
</tr>
<tr>
<td width="50%" valign="top">

### STAGE 02 · 主动获客与四维背调 ![Live](https://img.shields.io/badge/Live-已上线-16a34a?style=flat-square)

- **市场研究 & 找客 7 互斥分桶**：独立获客域不污染正式 CRM，精准区分目标买家、同行并支持误杀捞回与 Maps 抽屉核验。
- **四维企业背调**：围绕企业身份、产品匹配、直接进口信号、联系渠道逐条取证（`已核/待核/冲突/未查到`），单条证据撤销自动级联重算。
- **8 类硬门禁开发信**：保留 AI 原稿与人工编辑 Diff，**零自动群发**；手工发信后自动排定 **+3 / +7 跟进提醒**，全局同步永久禁联（DNC）。

</td>
<td width="50%" valign="top">

### STAGE 03 · 多渠道译聊与常驻 AI ![Live](https://img.shields.io/badge/Live-已上线-16a34a?style=flat-square)

- **Vela Browser 同屏多渠道**：直连 **WhatsApp、Meta Business、Zalo**（规划扩展 Email / LinkedIn / TikTok DM），持久登录态、双向实时译与时区感知。
- **全局右侧常驻 AI Bot**：在任意页面带着当前上下文随时调动 AI 同事——查历史、给回复策略、直接填输入框。
- **沉默客户智能唤醒**：自动识别沉默高意向商机，按原语境生成激活草稿并**直接载入原单聊框**供核对发送。

</td>
</tr>
<tr>
<td width="50%" valign="top">

### STAGE 04 · 零录入 AI-Native CRM ![Live](https://img.shields.io/badge/Live-已上线-16a34a?style=flat-square)

- **读聊自动建档，原话溯源**：按水位线增量扫描授权单聊，提炼规格、目的港、采购周期、商机阶段与 A/B/C/D 档位，每条结论锚定原话证据。
- **直写业务页 + 一键撤销**：支持每日定时整理与概览「一键同步刷新」，直接落盘客户档案并留轻量快照，彻底告别审批弹窗中转。
- **经营全景漏斗**：7 阶段销售漏斗、待关注订单与客户推进节奏一屏掌控。

</td>
<td width="50%" valign="top">

### STAGE 05 · 一单六语五联与反哺 ![Live + Roadmap](https://img.shields.io/badge/Live%20%2B%20Roadmap-持续演进-0284c7?style=flat-square)

- **聊天一键直出五联单（Live）**：单聊一键生成/更新草稿，一份订单同源驱动 **报价单 / PI / 销售合同 / 商业发票 / 装箱单**，高精度计算零矛盾。
- **6 语种版式与按需 PDF（Live）**：支持 **中/越/英/西/德/法** 正式版式、多公司抬头与电子印章、手动点译省额度、去敏只读分享链接。
- **履约追踪与复购反哺（Roadmap）**：延伸至订舱物流追踪、收款提醒，并将成单画像回流至前端选题与投流闭环。

</td>
</tr>
</table>

---

## 演进路线图（Roadmap）

<p align="center">
  <img src="./assets/vela-acrm-roadmap.svg" alt="Vela · ACRM 四阶段演进路线图（v1.0–v1.1 → v1.2 → v1.3 → v2.0）" width="100%" />
</p>

---

![面向人群 1](https://img.shields.io/badge/面向人群%201-外贸老板%20%7C%20出海品牌%20%7C%20业务团队-7c3aed?style=for-the-badge)

## 立即体验已落地的 0→1 核心闭环

前往 [GitHub Releases](https://github.com/Paul-Jeo/Vela/releases/latest) 下载开箱即用的桌面安装包（内嵌本地数据库与浏览器环境，无需配环境）：

| 平台 | 架构 | 安装包 |
| :--- | :--- | :--- |
| **Windows** | `x64`（Windows 10 / 11） | `Vela-1.1.0-win-x64.exe` |
| **macOS** | Apple Silicon（M1 / M2 / M3 / M4） | `Vela-1.1.0-mac-arm64.dmg` |
| **macOS** | Intel `x64` | `Vela-1.1.0-mac-x64.dmg` |

> 每次发布均附带 `SHA256SUMS.txt` 校验文件。安装与首次接入模型见 [快速上手指南](./docs/getting-started.md)。

<table>
<tr>
<td width="50%" valign="top">

**源头工厂 / 出海品牌主**

不再依赖割裂的代运营报表与手工表格，用同一套 AI-Native 系统把流量、询盘、客户资产与成单牢牢掌握在自己手里。

</td>
<td width="50%" valign="top">

**外贸 SOHO / 精锐业务团队**

1 个人 + 1 支 AI Agent 编队，扛起市场开发、跨时区多语种跟单、CRM 沉淀与专业六语单证制作。

</td>
</tr>
</table>

---

![面向人群 2](https://img.shields.io/badge/面向人群%202-AI--Native%20开发者%20%7C%20生态共建者-0284c7?style=for-the-badge)

## 为什么这套 AI-Native 底座能长出无限外贸工作流？

<table>
<tr>
<td width="50%" valign="top">

**原生多 Agent 宿主（BYOA）**

直接复用本机 **Antigravity、Codex、Claude Code**（常驻 ACP / CLI 会话复用）与 **DeepSeek、GLM、Kimi、WorkBuddy**，多账号自动轮换、配额感知，不赚模型差价。

</td>
<td width="50%" valign="top">

**Vela Browser 智能体浏览器内核**

持久登录态 + 增量 DOM/ARIA 快照 + 批量页面动作 + 防误发护栏——这是 Vela 能延伸到 **投流诊断、社媒选题、跨站查价** 的底层基石。

</td>
</tr>
<tr>
<td width="50%" valign="top">

**开放 Skills + MCP + Schemas 生态**

`SKILL.md`、`SOUL.md`、`MEMORY.md` 全部明文文件化，配 MCP 核心宿主与幂等工具回执；新增外贸环节只需封装 Skill，无需重写系统。

</td>
<td width="50%" valign="top">

**本地优先，数据自主**

Electron 安全沙箱 + 内嵌 PostgreSQL 17 + 独立 PDF 渲染引擎，客户聊天与报价底价留在本地，也支持团队私有化部署。

</td>
</tr>
</table>

### 开放生态目录

```text
Vela/
├── skills/                        # 官方外贸与浏览器标准 Agent Skills（持续扩展投流/选题 Skill）
│   ├── vela-browser/              # 内置浏览器空间、批量页面动作与安全防误发护栏
│   ├── vela-crm-analyst/          # 客户需求提炼、商机判断与原话证据核对规范
│   ├── vela-followup-strategist/  # 超时未回复与沉默客户分级跟进策略
│   └── vela-quote-assistant/      # 产品库/术语表对齐与五联单预填清单
├── schemas/                       # ACRM 结构化输出 JSON Schemas
│   ├── crm-extraction.schema.json
│   ├── crm-batch.schema.json
│   ├── order-prefill.schema.json
│   └── skill-manifest.schema.json
├── examples/                      # 外贸岗位灵魂模板（SOUL）、自动化编排与多语术语表
│   ├── souls/
│   ├── automations/
│   └── glossary/
└── docs/                          # ACRM 理念白皮书、快速上手与自定义 Skill 指南
```

深入阅读：[什么是 ACRM](./docs/what-is-acrm.md) · [自定义外贸 Skill 指南](./docs/custom-skills.md) · [核心源码仓 (trade-kit)](https://github.com/Paul-Jeo/trade-kit)

---

## 社区与共建

- 欢迎在 [GitHub Issues](https://github.com/Paul-Jeo/Vela/issues) 提出你最希望优先落地的全流程 Skill（如 Meta/Google 投流分析、社媒选题、特定行业报价、物流追踪等）。
- 欢迎通过 Pull Request 共建行业 Skill、外贸灵魂模板或术语表规范，详见 [CONTRIBUTING.md](./CONTRIBUTING.md)。
- 详见 [更新日志](./CHANGELOG.md) 与 [LICENSE](./LICENSE)。
