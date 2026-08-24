# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

A teaching repository for **harness engineering**: building the environment (tools, knowledge, context management, permissions) that surrounds an LLM agent. Its thesis: the agent *is* the model; everything in `agents/` is the harness around it. The repo reverse-engineers Claude Code's own architecture into 12 progressive, standalone Python sessions.

## Commands

```sh
pip install -r requirements.txt
cp .env.example .env   # set ANTHROPIC_API_KEY and MODEL_ID (or an Anthropic-compatible provider's base URL)

python agents/s01_agent_loop.py               # run any single session
python agents/s12_worktree_task_isolation.py  # end of the s01->s12 progression
python agents/s_full.py                       # capstone: all mechanisms combined
```

There is no shared test suite or lint config for `agents/` in this checkout — verify changes by running the affected session script directly.

Web platform (interactive docs/visualizations at `web/`):

```sh
cd web
npm install
npm run dev             # http://localhost:3000 (predev runs `npm run extract` first)
npm run build            # prebuild also runs `npm run extract`
npx tsc --noEmit         # type check (what CI runs)
```

`npm run extract` (`web/scripts/extract-content.ts`) pulls content from `agents/` and `docs/` into the site at build/dev time — if session source or docs change and the web app looks stale, re-run it.

## Architecture

### The invariant: one loop, never modified

Every session (`agents/s01_*.py` ... `s12_*.py`) is a **complete, standalone, runnable script** — not a module imported by later sessions. Each file is essentially the previous session's code plus exactly one new harness mechanism. The core loop introduced in s01 never changes across the whole progression:

```python
while True:
    response = client.messages.create(model=MODEL, system=SYSTEM, messages=messages, tools=TOOLS)
    messages.append({"role": "assistant", "content": response.content})
    if response.stop_reason != "tool_use":
        return
    results = [dispatch(tool_call) for tool_call in response.content if tool_call.type == "tool_use"]
    messages.append({"role": "user", "content": results})
```

To understand what session N teaches, diff `sN` against `s(N-1)` rather than reading it standalone — the delta *is* the lesson. New tools are added by registering a handler in the dispatch map; the loop itself is never touched.

### Two phases across s01-s12

- **s01-s06 — hardening a single agent**: agent loop -> dedicated tools (vs. bash-only) -> `TodoWrite` planning -> subagents for context isolation -> on-demand skill loading -> context compaction. Each addresses a specific failure mode of the previous session (e.g. s03 exists because long tasks lose track of progress as tool output crowds out the system prompt).
- **s07-s12 — multi-agent coordination**: a disk-persisted task graph (dependencies/parallelism, survives context compaction) -> backgrounding slow shell commands -> persistent teammate agents with a JSONL-file mailbox -> a request/response protocol for shutdown and plan approval between teammates -> self-organizing autonomous claiming of unassigned tasks -> per-task git worktree isolation so parallel agents never collide on the same files.

`agents/s_full.py` is the capstone: it combines every mechanism from s01-s11 (not s12, which is taught/tested separately) into one reference agent, with a REPL exposing `/compact`, `/tasks`, `/team`, `/inbox`.

### Model/provider configuration

Model selection is entirely env-driven (`MODEL_ID`, optional `ANTHROPIC_BASE_URL`) — no code changes needed to swap between Anthropic and Anthropic-compatible providers (MiniMax, GLM, Kimi, DeepSeek; see `.env.example` for base URLs and comparative benchmark notes).

### Repository layout

- `agents/` — the 12 runnable sessions + `s_full.py`. This is the code that matters; everything else supports it.
- `docs/{en,ja,zh}/sNN-*.md` — one design doc per session (problem -> solution -> diagram), mirrored in three languages. Read the doc for a session before its code; it explains *why*, the code only shows *how*.
- `skills/` — example Claude Code skills (`agent-builder`, `code-review`, `mcp-builder`, `pdf`), each a `SKILL.md`; referenced by s05's skill-loading mechanism as sample loadable knowledge.
- `web/` — Next.js app that renders the docs/source as an interactive site (step-through diagrams, source viewer). Not required to work through the sessions in `agents/`.

### Scope — intentionally out of scope

Per the README, this repo simplifies or omits several production mechanisms; don't assume they exist or extend the teaching sessions to add them unless asked:

- Full event/hook buses (e.g. `PreToolUse`, `SessionStart/End`, `ConfigChange`) — s12 has only a minimal append-only lifecycle event stream for teaching purposes.
- Rule-based permission governance and trust workflows.
- Session lifecycle controls (resume/fork) and advanced worktree lifecycle controls.
- Full MCP runtime details (transport/OAuth/resource subscribe/polling).

The team JSONL mailbox protocol (s09-s11) is a teaching implementation, not a claim about any specific production system's internals.
