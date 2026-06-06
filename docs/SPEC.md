# CodeMonkeys — Capability Specification (public preview)

## 1. Authentication

- Username + PIN (PBKDF2-HMAC-SHA256, 200k iterations, per-user salt)
- Mandatory per-user TOTP (RFC 6238); QR enrollment at registration
- First registered account becomes Owner; enrollment closes after it
- HMAC-signed session tokens, 7-day TTL; all endpoints fail closed
- SSH-only lockout recovery script

## 2. Agent runtime

Claude Code-style tool loop. Tools, all jailed to a workspace directory:

| Tool | Purpose |
|---|---|
| `read_file` / `write_file` / `edit_file` | file ops (edit = exact-match string replace) |
| `list_dir` / `glob_files` / `grep` | discovery |
| `bash` | shell, 180 s timeout, output-capped |
| `spawn_agent` | delegate to a corps specialist |

Loop ends on: final answer, max turns, user stop, or budget halt. Every step is
an immutable event (append-only JSONL) — replayable audit log.

## 3. Agent corps

15 specialist subagents defined as plain Markdown with YAML frontmatter
(`name`, `description`, `tools`, `model`). Doctrine:

- **Echelons** — Skirmish (solo) / Operation (≤4 subagents) / Campaign (≤8,
  planner first)
- **Tool allowlists** — each agent gets only its declared tools, enforced at
  call time
- **Tier routing** — agent's model class maps to a cost tier (t0…t3); the
  governor picks the cheapest enabled provider for that tier
- **Verification gates** — QA agent verifies changes; an adversarial red-team
  agent reviews high-risk deltas (auth, data, irreversible actions)
- **Reserve discipline** — spawn caps hold budget back for verify + one retry

## 4. Model providers

Runtime-configurable roster; each entry: kind (`openai`-compatible |
`anthropic`), base URL, model id, API key, tier, $/M token costs, enabled flag.
One unified in-memory conversation format converted per provider. Keys are
stored server-side on the data volume, write-only from the UI.

## 5. Cost governor

- Per-call ledger events: model, tokens in/out, USD estimate
- Per-session USD budget — loop halts when reached
- Tier routing sends cheap work to cheap models by default

## 6. Approval gate

Commands matching push / deploy / destructive patterns (`git push`, `rm -rf`,
host-deploy CLIs, `git reset --hard`, `sudo`, …) suspend the loop and render an
approval card in the UI. Deny returns a refusal to the agent; 1-hour timeout
defaults to deny.

## 7. Console UI

- Event stream (assistant text, collapsible tool calls, agent deploy/report
  lines, cost ledger, approval cards, errors)
- Voice input via the browser's Web Speech API (no API cost)
- File upload (lands in the agent workspace)
- Repo manager (clone by URL, branch + dirty indicators)
- Models & keys settings; live pixel-art swarm visualizer
- Vanilla JS + CDN CSS — no build step

## 8. Deployment model

Docker image (Python slim + git). Designed for Fly.io: persistent volume for
state, scale-to-zero when idle, HTTPS by default. **Must run as its own app
with its own volume — the agent executes code; isolate it.**
