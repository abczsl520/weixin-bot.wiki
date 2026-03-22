# 📝 Commands & Options

## CLI Options

```
npx weixin-bot [options]

Options:
  --provider <name>   openai | claude | gemini | ollama | codex | claude-code | custom
  --api-key <key>     API key for the provider
  --base-url <url>    Custom API base URL
  --model <name>      Model name (default: auto per provider)
  --echo              Echo mode (no AI, just echoes back)
  --login             Force re-login (new QR code)
  -h, --help          Show help
  -v, --version       Show version
```

## Environment Variables

| Variable | Provider |
|----------|----------|
| `OPENAI_API_KEY` | OpenAI, Codex |
| `ANTHROPIC_API_KEY` | Claude, Claude Code |
| `GEMINI_API_KEY` | Gemini |

Environment variables are checked automatically if no `--api-key` is provided.

## User Slash Commands

Users can send these to the bot in WeChat:

| Command | Response |
|---------|----------|
| `/clear` | 🗑️ Clears conversation history for that user |
| `/help` | Shows available commands |
| `/ping` | 🏓 Pong! (alive check) |
| `/status` | Shows uptime, message count, AI provider |

## Config Files

| Path | Permission | Description |
|------|-----------|-------------|
| `~/.weixin-bot/` | `700` | Config directory |
| `~/.weixin-bot/config.json` | `600` | Provider config (API key encrypted) |
| `~/.weixin-bot/token.json` | `600` | WeChat login session |

### Reset config
```bash
rm ~/.weixin-bot/config.json
npx weixin-bot  # Will run interactive setup again
```

### Force re-login
```bash
npx weixin-bot --login
```
