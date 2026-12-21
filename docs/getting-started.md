# 安装与快速上手（Getting Started）

## 1. 下载安装包

前往 [Vela Releases](https://github.com/Paul-Jeo/Vela/releases/latest) 选择对应系统版本：

- **Windows（64 位）**：下载 `Vela-*-win-x64.exe`，双击一键安装。
- **macOS（Apple Silicon M1–M4）**：下载 `Vela-*-mac-arm64.dmg`，拖入「应用程序」。
- **macOS（Intel）**：下载 `Vela-*-mac-x64.dmg`，拖入「应用程序」。

### 首次启动提示
- **Windows**：若系统弹出 SmartScreen 提示，点击「更多信息」→「仍要运行」。
- **macOS**：如系统提示“无法验证开发者”或“文件已损坏”，在终端运行一次：
  ```bash
  xattr -cr /Applications/Vela.app
  ```
  完成后即可正常双击启动。

---

## 2. 5 分钟跑通你的第一个 ACRM 工作流

1. **初始化公司资料**：首次打开后填写公司抬头、默认币种与常用外贸条款，即可进入工作台。
2. **接入聊天渠道**：在左侧进入「聊天」，扫码或登录你的 WhatsApp / Meta Business / Zalo 账号，开启接收与发送双向实时翻译。
3. **配置 AI 提供商账号**：进入「设置 → AI 提供商账号」，选择你已有的 Codex、Antigravity、Claude、DeepSeek、GLM 或 Kimi 账号。
4. **启用你的 ACRM Bot**：
   - 进入「Bots」页面，打开右侧「设置 → 连接器」，勾选授权整理的聊天账号；
   - 可直接参考 [`examples/souls/`](../examples/souls) 定制 Bot 灵魂，或按需勾选 [`skills/`](../skills) 里的外贸技能；
   - 点击自动化列表里的「立即运行」，Agent 将批量增量提炼客户需求，并把待核对事项汇总到右侧 **「需要你」** 收件箱。
5. **生成正式外贸单证**：从客户详情或聊天侧栏一键发起「单证预填」，确认后即可导出标准 PDF 报价单、PI、合同、箱单与商业发票。
