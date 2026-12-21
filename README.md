<p align="center">
  <img src="./assets/icon.svg" width="76" height="76" alt="Vela" />
</p>

<h1 align="center">Vela</h1>

<p align="center">
  <strong>本地优先的 AI 外贸桌面工作台 · Local-First AI Foreign Trade Desktop Workspace</strong><br/>
  WhatsApp / Meta Business / Zalo 三端实时沟通与双向翻译 · 本地 CRM · 外贸单证 · 多模型 AI Bots
</p>

<p align="center">
  <a href="https://github.com/Paul-Jeo/Vela/releases/latest">下载最新安装包</a> ·
  <a href="./skills">开放 Skills 规范</a> ·
  <a href="./CHANGELOG.md">更新日志</a> ·
  <a href="https://github.com/Paul-Jeo/Vela/issues">反馈与建议</a>
</p>

---

## 下载安装（Download）

前往 [GitHub Releases](https://github.com/Paul-Jeo/Vela/releases/latest) 下载对应系统的安装包（内置独立运行的便携数据库与渲染环境，开箱即用，数据留在本地电脑）：

| 平台 | 架构 | 安装包 |
| --- | --- | --- |
| **Windows** | `x64`（Win 10 / 11） | `Vela-1.0.2-win-x64.exe` |
| **macOS** | Apple Silicon（M1 / M2 / M3 / M4） | `Vela-1.0.2-mac-arm64.dmg` |
| **macOS** | Intel `x64` | `Vela-1.0.2-mac-x64.dmg` |

> **下载校验**：每次发版均附带 `SHA256SUMS.txt`，可在安装前核对文件哈希。

### 首次打开提示（未签名预览版）
- **Windows**：如遇 SmartScreen 蓝色提示，点击「更多信息」→「仍要运行」。
- **macOS**：将 `Vela.app` 拖入「应用程序」后，如系统提示“已损坏”或“无法验证开发者”，在终端执行一次：
  ```bash
  xattr -cr /Applications/Vela.app
  ```
  再正常双击打开即可。

---

## 核心特性

- **三端外贸实时沟通**：同屏集成 WhatsApp Web、Meta Business、Zalo Web，支持接收/发送双向实时翻译、客户当地时间识别、10 分钟未回复提醒与人工确认草稿。
- **本地优先数据隐私**：客户档案、聊天留存、产品库、术语库、知识库与单证全部保存在本机独立数据库，**业务数据不上传第三方云端**。
- **规范外贸单证**：覆盖报价单、形式发票（PI）、外贸合同、装箱单、商业发票的统一金额口径与中/外文 PDF 导出。
- **多模型 AI Bots 与中台协同**：直接复用你本机已有的 AI 账号与模型（Codex、Antigravity、Claude、DeepSeek、GLM、Kimi 等），支持自定义灵魂/记忆、批量增量 CRM 整理、任务审批（「需要你」收件箱）与内置浏览器辅助。

---

## 开放 Skills（[`skills/`](./skills)）

Vela 遵循标准 Agent Skill（`SKILL.md` + `references/`）格式，公开内置的 4 套外贸与浏览器 Skill 模板，方便你查阅、参考或按本公司业务规范自行扩展：

- [`skills/vela-browser`](./skills/vela-browser/SKILL.md)：内置浏览器任务空间、批量页面动作与安全防误发规则
- [`skills/vela-crm-analyst`](./skills/vela-crm-analyst/SKILL.md)：客户需求抽取、标签建议与证据核对规范
- [`skills/vela-followup-strategist`](./skills/vela-followup-strategist/SKILL.md)：沉默/待回复客户跟进优先级与双语草稿规范
- [`skills/vela-quote-assistant`](./skills/vela-quote-assistant/SKILL.md)：询盘与产品库/术语库对齐及单证预填检查清单

---

## 许可与说明（License）

- 本仓库公开用于 **安装包分发、公开 Skill 模板与 Issue 问题反馈**；Vela 桌面端核心源码不对外开源。
- 本仓库中的文档与 [`skills/`](./skills) 模板采用 MIT 许可；Releases 中的 Vela 桌面安装包为闭源专有软件，详见 [LICENSE](./LICENSE)。
