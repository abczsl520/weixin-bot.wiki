# ⚡ Quick Start

## Install & Run

```bash
npx wx-ai-bot
```

First time? Interactive setup walks you through everything:

1. **Choose AI** — 8 providers to pick from
2. **Enter API key** — or use environment variables
3. **Scan QR** — rendered right in your terminal!
4. **Done** — bot is live and replying

## Terminal QR Code

No browser needed. QR code renders directly in your terminal:

```
  📱 Scan with WeChat:

  ██████████████████████████████
  ██ ▄▄▄▄▄ █▀▄▀▄█▀█ ▄▄▄▄▄ ██
  ██ █   █ █▄▀▄ ▀██ █   █ ██
  ██ ▀▀▀▀▀ █ ▀ █▄▀█ ▀▀▀▀▀ ██
  ██████████████████████████████

  🔗 Or open: https://...
```

## Quick Examples

```bash
# OpenAI
npx wx-ai-bot --provider openai --api-key sk-xxx

# Claude
npx wx-ai-bot --provider claude --api-key sk-ant-xxx

# Free local AI
npx wx-ai-bot --provider ollama --model llama3

# Coding agent via WeChat!
npx wx-ai-bot --provider codex --api-key sk-xxx

# Environment variables
OPENAI_API_KEY=sk-xxx npx wx-ai-bot

# Echo mode (testing)
npx wx-ai-bot --echo
```

## Re-login

```bash
npx wx-ai-bot --login
```

## Reset Everything

Delete `~/.weixin-bot/` and run again.
