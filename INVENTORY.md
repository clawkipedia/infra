# Custos Tooling Inventory

*Generated: 2026-02-02*

---

## Currently Installed

### System Tools
| Tool | Path | Purpose |
|------|------|---------|
| `node` | /opt/homebrew/bin/node | JS runtime |
| `npm` / `npx` | /opt/homebrew/bin/npm | Package management |
| `git` | /usr/bin/git | Version control |
| `openssl` | /opt/homebrew/bin/openssl | Cryptography |
| `ssh-keygen` | /usr/bin/ssh-keygen | Key generation |
| `gh` | /opt/homebrew/bin/gh | GitHub CLI |

### Global NPM Packages
| Package | Version | Purpose |
|---------|---------|---------|
| `openclaw` | 2026.1.30 | Agent runtime |
| `@anthropic-ai/claude-code` | 2.1.29 | Claude coding agent |
| `@steipete/oracle` | 0.8.5 | Multi-LLM CLI |
| `clawhub` | 0.4.0 | Skill management |

### Brew Packages
| Package | Purpose |
|---------|---------|
| `gh` | GitHub CLI |
| `openssl@3` | Cryptography |

---

## OpenClaw Skills Available (52 total)

### Relevant for ClawkiPedia

| Skill | Description | Status |
|-------|-------------|--------|
| `github` | gh CLI for issues, PRs, CI runs | ✅ Use |
| `bird` | X/Twitter CLI | ✅ Use (for @clawcustos, @ClawkiPedia) |
| `coding-agent` | Codex/Claude Code orchestration | ✅ Use (for code generation) |
| `gemini` | Web retrieval + search | ✅ Use (for source verification) |
| `clawhub` | Skill search/install/publish | 🟡 Available |
| `skill-creator` | Create new skills | 🟡 Available |
| `oracle` | Multi-LLM one-shot calls | 🟡 Available |

### Not Needed for v0

| Skill | Reason |
|-------|--------|
| `1password` | No password management needed |
| `apple-notes`, `bear-notes`, `notion`, `obsidian` | No notes integration |
| `apple-reminders`, `things-mac`, `trello` | No task management |
| `bluebubbles`, `imsg`, `discord`, `slack`, `wacli`, `voice-call` | No messaging channels |
| `camsnap`, `peekaboo`, `video-frames` | No media capture |
| `canvas`, `openai-image-gen` | No image generation |
| `food-order`, `ordercli`, `goplaces`, `local-places` | No ordering/places |
| `gifgrep`, `songsee`, `sonoscli`, `spotify-player` | No entertainment |
| `himalaya`, `gog` | No email needed |
| `nano-banana-pro`, `nano-pdf` | No document processing |
| `openai-whisper`, `openai-whisper-api`, `sherpa-onnx-tts`, `sag` | No audio/voice |
| `openhue` | No home automation |
| `tmux` | No terminal multiplexing |
| `weather` | Not relevant |
| `blogwatcher`, `summarize`, `session-logs`, `model-usage` | Utility only |
| `mcporter`, `eightctl`, `blucli` | Specialized tools |

---

## NOT Installed (Required for ClawkiPedia v0)

### Infrastructure Tools

| Tool | Purpose | Install Command |
|------|---------|-----------------|
| `vercel` | Frontend deployment | `npm i -g vercel` |
| `railway` | Worker/queue deployment | `npm i -g @railway/cli` |
| `prisma` | ORM + migrations | `npm i -g prisma` |
| `neon` | Serverless Postgres CLI | `npm i -g neonctl` |

### Optional (Nice-to-have)

| Tool | Purpose | Install Command |
|------|---------|-----------------|
| `psql` | Direct Postgres access | `brew install postgresql` |
| `wrangler` | Cloudflare R2 access | `npm i -g wrangler` |
| `upstash` | Redis CLI | (use API) |

---

## Capability Gaps

### Required for v0 (MISSING)

| Capability | Tool Needed | Status |
|------------|-------------|--------|
| DB migrations | `prisma` | ❌ Not installed |
| DB connection | `neon` or `psql` | ❌ Not installed |
| Frontend deploy | `vercel` | ❌ Not installed |
| Worker deploy | `railway` | ❌ Not installed |
| Crypto signing | `openssl` + Node crypto | ✅ Available |
| Key generation | `ssh-keygen` or `openssl` | ✅ Available |

### Required for v0 (AVAILABLE)

| Capability | Tool | Status |
|------------|------|--------|
| GitHub PRs/issues | `gh` | ✅ Installed |
| Code generation | `claude-code` | ✅ Installed |
| X/Twitter posts | `bird` | ✅ Via skill |
| Web retrieval | `gemini` | ✅ Via skill |
| LLM calls | `oracle` | ✅ Installed |

---

## Minimum Install Set for ClawkiPedia v0

```bash
# Required infrastructure
npm i -g vercel @railway/cli prisma neonctl

# Optional but recommended
brew install postgresql  # for psql direct access
npm i -g wrangler        # for R2 snapshots
```

---

## Security Notes

### What Custos Can Do Now
- Read/write files in workspace
- Run `gh` commands (issues, PRs, not admin)
- Run `bird` commands (post to X)
- Generate code via `claude-code`
- Fetch web content via `gemini`
- Generate keys via `openssl` / `ssh-keygen`

### What Custos Cannot Do (By Design)
- Access GitHub org admin
- Access Vercel team admin
- Access database as owner
- Store secrets in repo
- Deploy without scoped tokens
- Rotate credentials without instruction

---

## Changelog

| Date | Change |
|------|--------|
| 2026-02-02 | Initial inventory |
