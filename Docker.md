# 🐳 Docker

## Build

```bash
git clone https://github.com/abczsl520/weixin-bot.git
cd weixin-bot
docker build -t weixin-bot .
```

## Run

```bash
# With API key flag
docker run -it \
  -v weixin-bot-data:/home/botuser/.weixin-bot \
  weixin-bot --provider openai --api-key sk-xxx

# With environment variable
docker run -it \
  -v weixin-bot-data:/home/botuser/.weixin-bot \
  -e OPENAI_API_KEY=sk-xxx \
  weixin-bot

# Ollama (connect to host network)
docker run -it \
  --network host \
  -v weixin-bot-data:/home/botuser/.weixin-bot \
  weixin-bot --provider ollama --model llama3
```

## What's Inside

- **Base**: `node:22-alpine` (minimal, ~50MB)
- **User**: Runs as `botuser` (non-root)
- **Dependencies**: Zero — just Node.js
- **Volume**: `/home/botuser/.weixin-bot` for persistent config/token

## Docker Compose

```yaml
version: '3.8'
services:
  weixin-bot:
    build: .
    stdin_open: true
    tty: true
    volumes:
      - weixin-bot-data:/home/botuser/.weixin-bot
    environment:
      - OPENAI_API_KEY=sk-xxx
    command: ["--provider", "openai"]

volumes:
  weixin-bot-data:
```

## Notes

- First run requires `-it` (interactive) for QR code scanning
- After first login, token is saved — subsequent runs can be non-interactive
- Config volume persists across container restarts
