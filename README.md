# 🐒 CodeMonkeys

**Your own coding agents. Any model. Any browser. Your server.**

> 🚧 **Preview** — CodeMonkeys is incubating in a private repo. This is the public
> spec and roadmap; releases will be published here. Watch the repo to be there
> when we release the monkeys.

## What it is

CodeMonkeys is an open, self-hosted web coding console: a Claude Code-style
autonomous coding agent you run on your own server (Fly.io or any Docker host)
and drive from any browser — Chromebooks included. Bring your own API key for
any model provider; an agent corps does the work; a cost governor keeps the
bill honest; nothing ships without your approval.

## Why

- **No provider lock-in.** Any OpenAI-compatible endpoint (Gemini, OpenRouter —
  including its $0 free models — DeepSeek, …) plus native Anthropic. Switch
  models mid-project from the UI.
- **Credit outages shouldn't stop you.** When one provider runs dry, point the
  same agents at another and keep building.
- **Cost is a system problem, not a user problem.** Tiered model routing
  (t0 cheap → t3 frontier), a per-session USD budget, and a visible cost ledger
  on every model call.
- **Autonomy with a leash.** Pushes, deploys, and destructive commands pause the
  agent until a human clicks APPROVE.

## How it works

```
 Browser ── login (PIN + TOTP) ──► your server
   │ chat · voice (Web Speech) · file upload · approval cards
   ▼
 Commander agent ──► tools: read/write/edit/glob/grep/bash (workspace-jailed)
   │
   ├─ spawn_agent ──► agent corps: 15 specialists (recon, engineering,
   │                  QA, red-team, planning) — tool allowlists, spawn caps,
   │                  tier-routed models, mandatory verification doctrine
   └─ cost governor ──► cheapest model that can do the job; budget halt
```

Single-file Python backend, vanilla JS frontend, JSON-on-volume storage —
no database, no build step, auditable end to end. Pixel-art gold-on-black
console with a live swarm visualizer, because tools should be a joy to look at.

## Status & roadmap

See [docs/ROADMAP.md](docs/ROADMAP.md). Spec: [docs/SPEC.md](docs/SPEC.md).

## Fleet

- **HQ:** https://github.com/subtiliorars-sys/CodeMonkeys
- **Connectome:** https://github.com/subtiliorars-sys/neural-network/tree/main/connectome

## License

MIT.
