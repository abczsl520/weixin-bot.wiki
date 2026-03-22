# 🔄 Auto-Reconnect

## How It Works

When the WeChat session expires (error code `-14` or `-13`), `weixin-bot` automatically recovers:

```
  ⚠️ Session expired (code: -14)
  🔄 Reconnecting (1/5) in 3s...

  📱 Scan with WeChat:
  [QR Code in terminal]

  ✅ Reconnected!
  [Resumes message polling]
```

## Retry Strategy

| Attempt | Wait Time |
|---------|-----------|
| 1 | 3 seconds |
| 2 | 5 seconds |
| 3 | 10 seconds |
| 4 | 20 seconds |
| 5 | 30 seconds |

After 5 failed attempts, `weixin-bot` exits with an error message.

## What Triggers Reconnect

- `errcode: -14` — Token expired
- `errcode: -13` — Session invalid

## What Happens During Reconnect

1. Detects expired session from `getUpdates` response
2. Waits with exponential backoff
3. Initiates fresh QR login
4. Saves new token to `~/.weixin-bot/token.json`
5. Resets message cursor (`buf`)
6. Resumes normal polling

## Manual Re-login

If auto-reconnect fails, force a fresh login:

```bash
npx weixin-bot --login
```
