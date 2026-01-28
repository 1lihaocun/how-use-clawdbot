---
title: Clawdbot从下载到接入Discord（macOS）
date: 2026-01-28
tags:
  - clawdbot
  - 教程
  - discord
  - macOS
---

# Clawdbot 从下载到启动服务再到接入 Discord（macOS）

> 目标：在 macOS 上安装 Clawdbot，使用 **OpenAI Codex（代码订阅）** 作为模型来源，启动本地 Gateway（网关）服务，并通过 **Discord Bot（机器人）** 与 Clawdbot 对话，最终实现“开机常驻 + 随时可用”。

> [!warning] 安全提醒
> - **不要**把任何 token（令牌）/API key（接口密钥）贴到群聊或公开文档。
> - 本文只写“放在哪里/如何配置”，不记录真实密钥。

---

## 0. 总览（流程图）

```
准备环境 → 安装 Clawdbot → 配置（Workspace/模型） → 创建 Discord Bot → 配置 Discord Token → 启动 Gateway → 验证可用 → 设置常驻
```

---

## 1. 准备环境

### 1.1 系统与网络
- macOS
- 能访问 Discord（必要时确保网络可用）

### 1.2 Node.js 版本
Clawdbot 依赖较新的 Node.js。

```bash
node -v
```
- 建议：Node.js ≥ 22

> [!tip] 如果 node 版本不够
> 用你习惯的方式升级即可（例如 nvm（Node 版本管理器）或 brew（Homebrew 包管理器））。

---

## 2. 安装 Clawdbot

### 2.1 官方安装命令（你真实执行成功）
```bash
curl -fsSL https://clawd.bot/install.sh | bash
```

安装过程中你看到过（自动完成）：
- 自动检测 macOS
- 自动检查 Homebrew（Homebrew（包管理器））
- 自动校验 Node ≥ 22
- `npm install clawdbot`

### 2.2 验证是否安装成功
你可以用任意一个命令验证：

```bash
clawdbot --version
```

或者你后面直接用到了（能运行就说明安装成功）：

```bash
clawdbot status
```

---

## 3. 初始化与配置 Clawdbot（关键）

你提到你是用 **OpenAI Codex（代码订阅）**，所以配置流程会很简单。

### 3.1 进入交互式配置（你真实执行）
```bash
clawdbot configure
```

你在配置里真实选择的是：
- Gateway 运行位置：Local（本机）
- Workspace（工作区）：`/Users/zhangrunzhao/clawd`

### 3.2 Workspace 确认后自动写入配置（你真实见到的提示）
你看到过类似输出（不是命令，但很关键）：
- Workspace OK: `~/clawd`
- Sessions OK: `~/.clawdbot/agents/main/sessions`
- Updated `~/.clawdbot/clawdbot.json`

📌 对应的真实配置文件路径：
- `~/.clawdbot/clawdbot.json`

### 3.3 选择/确认默认模型为 openai-codex
你可以用命令确认默认模型：

```bash
clawdbot models status --plain
```

期望看到：
- `openai-codex/gpt-5.2`

如果不是，设置为：
```bash
clawdbot models set openai-codex/gpt-5.2
```

> [!note] 关于 Codex OAuth（订阅登录）
> 你当前是通过 openai-codex（Codex OAuth）在使用，不需要 OpenAI API key（接口密钥）。

---

## 4. 创建 Discord Bot（机器人）并邀请进服务器

### 4.1 创建 Bot
在 Discord Developer Portal（开发者后台）：
- 新建 Application（应用）
- 添加 Bot（机器人）
- 复制 Bot Token（机器人令牌）

### 4.2 开启必要的 Intents（意图）
在 Bot 设置中开启：
- Message Content Intent（消息内容意图）（重要）
- Server Members Intent（服务器成员意图）（推荐）

### 4.3 邀请 Bot 进你的服务器
OAuth2 URL Generator：
- Scopes（范围）：`bot`、`applications.commands`
- Bot Permissions（权限）：至少包含 View Channels（查看频道）、Send Messages（发消息）、Read Message History（读历史）

---

## 4. 接入 Discord（最关键部分）

### 4.1 在 configure 中选择 Discord 渠道（你真实做过）
在交互式配置里你选择的是：
- Discord (Bot API)

### 4.2 输入 Discord Bot Token（你真实做过）
你在提示里输入过：
- Enter Discord bot token

Token 来源（你真实路径）：
- Discord Developer Portal → Bot → Reset Token → Copy

> [!warning] 安全提醒
> Token（令牌）不要发到聊天里，也不要写进公开仓库。

### 4.3 配置 Discord 频道 Allowlist（你成功过）
你在交互里输入过类似：
- `#clawdbot`

并看到解析结果：
- Resolved channels: `1465581013118750775`

> [!tip] allowlist（允许列表）是什么
> 它用来限制机器人只在指定频道/私信里工作，避免“全服到处回复”。

---

## 5. 启动 Gateway（调试模式）

### 5.1 手动启动 Gateway（你多次用过）
```bash
clawdbot gateway
```

你看到过的关键成功日志包括：
- `[gateway] listening on ws://127.0.0.1:18789`
- `[discord] logged in to discord as XXXXX`
- `[ws] webchat connected`

📌 这是 Discord 能说话的前提。

---

## 6. 查看运行状态（你反复使用）

### 6.1 查看整体状态（非常关键）
```bash
clawdbot status
```

成功状态特征（你看到过）：
- Gateway: reachable
- Channel: Discord ON
- Sessions: active

---

## 7. 安装为后台常驻服务（macOS）

### 7.1 安装 LaunchAgent（你成功过）
```bash
clawdbot gateway install
```

输出类似：
- Installed LaunchAgent: `/Users/zhangrunzhao/Library/LaunchAgents/com.clawdbot.gateway.plist`

### 7.2 后台运行后验证
```bash
clawdbot gateway status
```

你看到过类似：
- Runtime: running
- Service: LaunchAgent (loaded)

---

## 8. 常用维护命令（你真实用过）

### 8.1 重启 Gateway（解决休眠 / 断线）
```bash
clawdbot gateway restart
```

### 8.2 停止 Gateway
```bash
clawdbot gateway stop
```

---

## 9. 避坑（macOS 教程不要写这些命令）

> [!warning] 明确避坑
> 这些是 Windows / PowerShell / 错误上下文，mac 教程必须避免：
> - `npx clawdbot gateway install`（mac 不需要）
> - `schtasks`（Windows only）
> - `where node`（Windows）

---

## 10. 最小命令集（最干净版本）

如果你只想保留最干净版本，可以只写：

```bash
brew install node@22
node -v
curl -fsSL https://clawd.bot/install.sh | bash
clawdbot configure
clawdbot gateway
clawdbot status
clawdbot gateway install
```

---

## 11. 主动发送消息（私信）怎么用（补充）

你这边已经验证过：要主动私信某个用户，target（目标）必须用明确前缀：
- `user:<用户id>`

例如：
- `user:146557969252452`

（纯数字 id 可能会出现 Unknown Channel（未知通道））。
