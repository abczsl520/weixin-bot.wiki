# 🇨🇳 中文文档

## 一键启动

```bash
npx weixin-bot
```

扫码 → 选 AI → 搞定。就这么简单。

## 支持 8 种 AI

| 提供商 | 命令 | 说明 |
|--------|------|------|
| OpenAI | `--provider openai --api-key sk-xxx` | GPT-4o 系列 |
| Claude | `--provider claude --api-key sk-ant-xxx` | Anthropic Claude |
| Gemini | `--provider gemini --api-key xxx` | Google Gemini，有免费额度 |
| Ollama | `--provider ollama --model llama3` | 本地运行，完全免费 |
| Codex 🆕 | `--provider codex` | OpenAI 编程 Agent，能写代码 |
| Claude Code 🆕 | `--provider claude-code` | Anthropic 编程 Agent |
| 自定义 | `--provider custom --base-url URL` | 任何 OpenAI 兼容 API |
| 回声 | `--echo` | 测试用 |

## 终端二维码

不需要打开浏览器，二维码直接在终端显示：

```
  📱 用微信扫码:

  ██████████████████████████████
  ██ ▄▄▄▄▄ █▀▄▀▄█▀█ ▄▄▄▄▄ ██
  ██ █   █ █▄▀▄ ▀██ █   █ ██
  ██ ▀▀▀▀▀ █ ▀ █▄▀█ ▀▀▀▀▀ ██
  ██████████████████████████████
```

## 安全特性

- 🔐 API 密钥 AES-256-CBC 加密存储，绑定机器指纹
- 📁 配置文件权限 600，目录权限 700
- 🪵 日志自动脱敏（`sk-abc...xyz`）
- 🚦 每用户限流（3秒冷却 + 每分钟10条）
- 🐳 Docker 非 root 运行

## 自动重连

Session 过期自动重新登录，指数退避（3s→5s→10s→20s→30s），最多5次。

## Docker 部署

```bash
docker build -t weixin-bot .
docker run -it -v weixin-bot-data:/home/botuser/.weixin-bot -e OPENAI_API_KEY=sk-xxx weixin-bot
```

## 用户命令

在微信里发给 bot：

| 命令 | 说明 |
|------|------|
| `/clear` | 清除对话历史 |
| `/help` | 显示帮助 |
| `/ping` | 检查 bot 是否在线 |
| `/status` | 显示运行时间和消息统计 |

## 重要说明

- 使用微信官方 iLink Bot API，**不是 hook**，零封号风险
- Bot 只能收到用户主动发给它的消息
- 所有数据在你本地处理，不经过第三方服务器
- 需要 Node.js 18+

## 相关项目

- [weixin-bot-sdk](https://github.com/abczsl520/weixin-bot-sdk) — 完整 SDK，支持媒体、TypeScript、事件驱动
- [weixin-bot-sdk Wiki](https://github.com/abczsl520/weixin-bot-sdk/wiki) — SDK 文档、API 参考、架构说明
