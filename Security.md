# 🔒 Security

## API Key Encryption

Your API keys are **never stored in plaintext**.

```
User enters key → AES-256-CBC encrypt → ~/.weixin-bot/config.json
                         ↑
              Machine-bound key (hostname + homedir + username → SHA-256)
```

What's actually on disk:
```json
{
  "provider": "openai",
  "model": "gpt-4o",
  "_encKey": "955701bf...:77da7c3b..."
}
```

The `_encKey` is `IV:ciphertext` — not your API key.

## File Permissions

| Path | Permission | Meaning |
|------|-----------|---------|
| `~/.weixin-bot/` | `700` | Only you can access |
| `config.json` | `600` | Only you can read/write |
| `token.json` | `600` | Only you can read/write |

Set automatically on every save.

## Log Masking

API keys never appear in logs:
```
  AI: openai (gpt-4o-mini)
  Key: sk-tes...def          ← always masked
```

User messages are sanitized (newlines stripped, length capped) to prevent log injection.

## Rate Limiting

| Limit | Value |
|-------|-------|
| Cooldown between messages | 3 seconds per user |
| Max messages per minute | 10 per user |

Exceeding limits → friendly "请稍等" response.

## Network

- All connections use **HTTPS** (TLS)
- No telemetry, no phone-home, no third-party servers
- Data flows: Your machine ↔ WeChat API ↔ AI Provider. That's it.

## Recommendations

1. Prefer environment variables over `--api-key` flag:
   ```bash
   OPENAI_API_KEY=sk-xxx npx weixin-bot
   ```
2. Rotate API keys periodically
3. Use Docker for production
4. Never commit `~/.weixin-bot/` to git
