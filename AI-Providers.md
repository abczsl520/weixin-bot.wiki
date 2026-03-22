# 🧠 AI Providers

## All 8 Providers at a Glance

| # | Provider | Command | Free? |
|---|----------|---------|-------|
| 1 | **OpenAI** | `--provider openai --api-key sk-xxx` | No |
| 2 | **Claude** | `--provider claude --api-key sk-ant-xxx` | No |
| 3 | **Gemini** | `--provider gemini --api-key xxx` | Free tier |
| 4 | **Ollama** | `--provider ollama --model llama3` | ✅ Free (local) |
| 5 | **Codex** 🆕 | `--provider codex --api-key sk-xxx` | No |
| 6 | **Claude Code** 🆕 | `--provider claude-code --api-key sk-ant-xxx` | No |
| 7 | **Custom** | `--provider custom --base-url URL --api-key KEY` | Varies |
| 8 | **Echo** | `--echo` | ✅ Free |

---

## Chat Providers

### OpenAI
```bash
npx weixin-bot --provider openai --api-key sk-xxx --model gpt-4o
```
Default: `gpt-4o-mini` · [Get API key](https://platform.openai.com/api-keys)

### Claude
```bash
npx weixin-bot --provider claude --api-key sk-ant-xxx
```
Default: `claude-sonnet-4-20250514` · Native Messages API · [Get API key](https://console.anthropic.com/)

### Gemini
```bash
npx weixin-bot --provider gemini --api-key xxx
```
Default: `gemini-2.0-flash` · Free tier available · [Get API key](https://aistudio.google.com/apikey)

### Ollama (Local, Free)
```bash
ollama serve  # Start Ollama first
npx weixin-bot --provider ollama --model llama3
```
Runs entirely on your machine · [Install Ollama](https://ollama.ai)

### Custom
```bash
npx weixin-bot --provider custom --base-url https://api.openrouter.ai/v1 --api-key xxx
```
Works with: OpenRouter, Groq, Together AI, vLLM, any OpenAI-compatible endpoint.

---

## 🤯 Agent Providers

These aren't chatbots — they're **coding agents**. They can read files, write code, and run commands.

### Codex (OpenAI)
```bash
npm i -g @openai/codex  # Install CLI first
npx weixin-bot --provider codex --api-key sk-xxx
```
Send "write a Python script that..." via WeChat → Codex writes actual code on your machine.

### Claude Code (Anthropic)
```bash
npm i -g @anthropic-ai/claude-code  # Install CLI first
npx weixin-bot --provider claude-code --api-key sk-ant-xxx
```
Same concept, powered by Claude. Default model: `sonnet`.

### ⚠️ Agent Safety
- Agents have **full filesystem access** — be careful what you ask
- 120 second timeout per message
- Best for coding tasks, not casual chat
- `weixin-bot` checks if the CLI is installed during setup
