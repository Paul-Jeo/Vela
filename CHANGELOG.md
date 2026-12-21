# Changelog

## v1.0.2 (2026-12-21)

- **桌面端打包优化**：对桌面运行产物启用安全逐文件压缩并移除 SourceMap，同时保留内置 `skills/` 标准 Markdown 结构。
- **全局窗口体验升级**：统一顶部拖拽栏与左右面板开关布局，支持 Bots 工作台三栏与聊天页右侧栏自由拖动调宽并自动记忆；精简聊天页顶栏并将「10 分钟未回复提醒」开关收口至右侧「翻译与会话设置」。
- **Bots 与 CRM 提速升级**：
  - 新增统一「需要你」审批收件箱与 Bot 对话 Markdown 渲染、消息引用/回溯重跑/粘贴图片与文件；
  - 支持多平台（WhatsApp / Meta / Zalo）统一双向翻译样式与 CRM 自动建档提炼；
  - 支持批量增量 CRM 提炼提速、运行中随时取消与实时进度显示；
  - 内置 4 套标准架构外贸与浏览器 Skill（`vela-browser`、`vela-crm-analyst`、`vela-followup-strategist`、`vela-quote-assistant`）。
- **安装产物**：提供 `Vela-1.0.2-win-x64.exe`、`Vela-1.0.2-mac-arm64.dmg`、`.zip`、`Vela-1.0.2-mac-x64.dmg`、`.zip` 及 `SHA256SUMS.txt`。
