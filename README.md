# OpenClaw Guides

Hands-on tutorials for [OpenClaw](https://openclaw.ai), the open-source AI agent platform that took off in early 2026. These guides are written from actually running it — not paraphrasing the docs.

Full write-ups with copy-paste steps live at **[openclawagent.us](https://openclawagent.us/)**. This repo is a compact index plus a quick-reference for the settings you keep forgetting.

## Tutorial index

### Install & deploy
- [Install OpenClaw on Windows](https://openclawagent.us/guides/install-openclaw-windows.html)
- [Install OpenClaw on macOS](https://openclawagent.us/guides/install-openclaw-macos.html)
- [Install OpenClaw on Linux (native)](https://openclawagent.us/guides/install-openclaw-linux.html)
- [Install OpenClaw with Docker](https://openclawagent.us/guides/install-openclaw-docker.html)
- [Run OpenClaw on a VPS (24/7)](https://openclawagent.us/guides/run-openclaw-vps.html)

### Configure & connect
- [config.json explained](https://openclawagent.us/guides/configure-openclaw-config.html)
- [Connect a model provider (Claude / OpenAI / OpenRouter)](https://openclawagent.us/guides/connect-openclaw-model-provider.html)
- [Run local models with Ollama](https://openclawagent.us/guides/run-openclaw-ollama-local.html)
- [Connect OpenClaw to a Telegram bot](https://openclawagent.us/guides/connect-openclaw-telegram-bot.html)
- [Connect OpenClaw to Discord](https://openclawagent.us/guides/connect-openclaw-discord.html)

### Automate & extend
- [Schedule tasks with Cron](https://openclawagent.us/guides/schedule-openclaw-cron-tasks.html)
- [Trigger workflows with webhooks](https://openclawagent.us/guides/openclaw-webhooks.html)
- [Connect MCP servers](https://openclawagent.us/guides/openclaw-mcp-servers.html)
- [Build your first OpenClaw skill](https://openclawagent.us/guides/build-first-openclaw-skill.html)
- [Automate email (Gmail)](https://openclawagent.us/guides/openclaw-email-automation.html)

### Security & hardening
- [OpenClaw gateway security — don't get hijacked](https://openclawagent.us/guides/openclaw-gateway-security.html)
- [Prompt injection defense](https://openclawagent.us/guides/openclaw-prompt-injection.html)

### Operate & maintain
- [How memory works (and what it actually remembers)](https://openclawagent.us/guides/openclaw-memory.html)
- [Backup & restore](https://openclawagent.us/guides/backup-restore-openclaw.html)
- [How to update OpenClaw](https://openclawagent.us/guides/update-openclaw.html)
- [Troubleshooting guide](https://openclawagent.us/guides/openclaw-troubleshooting.html)

### Compare & decide
- [OpenClaw vs Claude Code](https://openclawagent.us/guides/openclaw-vs-claude-code.html)
- [OpenClaw vs n8n & alternatives](https://openclawagent.us/guides/openclaw-alternatives.html)

## Full guides in this repo

Three complete guides are included as Markdown, so the repo is more than an index:

- [Install OpenClaw on Windows](guides/install-openclaw-windows.md) — step-by-step, from Node.js to your first Telegram message
- [Gateway security: don't get hijacked](guides/openclaw-gateway-security.md) — auth, sandboxing, and prompt-injection defense
- [Build your first OpenClaw skill](guides/build-first-openclaw-skill.md) — a working example and the mistakes to avoid

## Quick reference

> Commands change between releases. Treat this as a mental model, not copy-paste — verify against the official docs before running anything.

| Concern | Rule of thumb |
|---------|---------------|
| Where does OpenClaw run? | Locally on your machine, or on a VPS / Docker for 24/7 uptime |
| Where does your data live? | On your machine — it runs locally, not in someone else's cloud |
| What's the gateway? | The boundary that exposes your agent (webhooks, Telegram, etc.) — lock it down with auth before exposing it |
| Local models | Ollama works, but expect slower multi-step behavior; good for privacy and volume, weaker for long reasoning |
| Email automation | Draft, don't auto-send — keeps hallucinations from hitting real inboxes |

## Why these guides

I build embedded and Linux systems for a living, so the OpenClaw stack — Node, VPS deployment, webhooks, cron, Modbus-style automation — is basically my day job. These guides are the notes I wish I'd had, written after actually getting it running rather than after reading someone else's blog.

The full site is [openclawagent.us](https://openclawagent.us/). If a guide saved you time, a star helps — and corrections are welcome via issues.

## License

[MIT](LICENSE)
