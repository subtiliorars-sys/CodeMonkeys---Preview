# CodeMonkeys — Roadmap

## v0.1 — Console MVP ✅ (built, private)

- PIN + TOTP auth, Owner-gated console
- Agent loop with jailed tools; corps subagents with allowlists + tier routing
- Multi-provider models (OpenAI-compatible + Anthropic), runtime key config
- Cost ledger + per-session budget halt
- Approval gates for push/deploy/destructive commands
- Voice input, file upload, repo clone, pixel-art console + swarm view
- Fly.io deploy, scale-to-zero

## v0.2 — Self-correcting agents

- **Lint/LSP feedback loop**: run linters/compilers after every edit and feed
  diagnostics back to the agent (generate → verify → self-correct)
- **Architect mode**: frontier model plans, cheap model executes
- Parallel subagents with git-worktree isolation
- Recovery codes; richer swarm visualizer

## v0.3 — Free-compute bridges & automation

- Bridge adapters for free coding backends (subscription-token providers,
  free-tier gateways) so routine work costs $0 in API credits
- CLI delegation: drive open-source terminal agents as worker processes
- Issue-to-PR pipeline (issue in → plan → swarm → PR out)
- Webhooks / scheduled runs

## v1.0 — Public release (this repo)

- Hardened multi-user auth, rate limiting, vendored assets
- One-command deploy; documentation site
- Code published here under MIT
