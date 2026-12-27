---
title: "Auditing Always-On Context and Prompt Caching in Antigravity"
date: 2026-12-27T22:46:00+08:00
location: "Singapore"
tags: ["antigravity"]
summary: "How Google Antigravity budgets always-on context, handles implicit prompt caching, and how I built a token-first audit skill wired through skills.json."
draft: false
---

Installing skills, rules, plugins, and [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) servers in [Google Antigravity](https://antigravity.google/) adds hidden tokens before your first message. Every turn shares one context window across system instructions, tool schemas, active rules, conversation history, and reasoning tokens. I treat that context window like RAM rather than a hard drive.

I built [**`inspect-agy-setup`**](https://github.com/tohweizhong/agent-skills/tree/main/skills/inspect-agy-setup) to measure what loads on every turn versus what stays on demand. While building it, I also learned how Antigravity budgets customizations, handles prompt caching, and discovers skills from external git repositories.

## How Antigravity Budgets Always-On vs On-Demand Context

Antigravity separates customizations into distinct budgets so one bulky file does not crowd out the whole session.

```mermaid
flowchart LR
    subgraph AlwaysOn["Always-On Prefix (Every Turn)"]
        Rules["Rules: GEMINI.md / AGENTS.md (20k tok budget)"]
        Stubs["Skill Stubs: name + description (20k tok budget)"]
        MCP["MCP Tool Schemas (every connected server)"]
    end
    subgraph OnDemand["On-Demand (0 Tokens Until Triggered)"]
        Bodies["Full SKILL.md Bodies + references/"]
    end
    Rules --> Cache["Implicit Prefix Cache"]
    Stubs --> Cache
    MCP --> Cache
    Cache --> Model["Gemini Model Turn"]
    Bodies -.->|"loaded when activated"| Model
```

- **Rules budget (`20,000` tokens):** Global and workspace `GEMINI.md` and `AGENTS.md` files, plus enabled plugin `rules/AGENTS.md` files, load inline on every turn. Antigravity caps each rule file at `24,000` bytes and truncates overflow on line boundaries. If total rules exceed `20,000` tokens, Antigravity demotes overflow files to file-path pointers that the agent reads on demand.
- **Customization budget (`20,000` tokens):** User skill summaries, subagent descriptions, and workflows share a separate `20,000`-token budget. Antigravity uses **progressive disclosure** for skills. Progressive disclosure injects only each skill's `name`, `description`, and path into the system prompt, while the full `SKILL.md` body costs zero tokens until triggered.
- **MCP tool schemas (always-on):** [MCP](https://antigravity.google/docs/mcp) is an open protocol that connects an AI agent to external tools and data sources. Every connected MCP server injects its full tool JSON schemas into the system prompt on every turn. Unused MCP servers are often the fastest way to burn context and quota.

## How Implicit Prompt Caching Works (and What Breaks It)

Gemini models on Antigravity rely on **implicit prefix caching**. Implicit prefix caching lets the model reuse computed state across consecutive turns whenever the leading tokens of the prompt stay identical. High cache hit rates cut both latency and input token cost.

Four actions invalidate that cached prefix and cause a cache miss:

- **Editing always-on rules or skills mid-session:** Editing `GEMINI.md`, `AGENTS.md`, or a skill description changes the start of the prompt.
- **Toggling or reconnecting MCP servers:** Adding, removing, or reconnecting a server changes the injected tool schema block.
- **Restarting the language server or idling past TTL:** A fresh process or expired cache time-to-live forces a full prefix recompute.
- **Unbounded `PreInvocation` hooks:** Lifecycle hooks in `hooks.json` run shell commands at agent events. A `PreInvocation` hook fires before every model call inside a turn, not once per user message. If that hook injects text without gating on `invocationNum == 0`, it appends duplicate steps after every tool call and bloats the trajectory.

## Designing `inspect-agy-setup` and Version-Controlling Skills

I wrote `inspect-agy-setup` as a global skill paired with a zero-dependency Python script (`inspect-setup.py`). The script walks `~/.gemini/config/` and climbs from the current workspace up to the `.git` root to collect rules, skills, plugins, MCP configs, and hooks.

Two design constraints shaped the script:

- **Never read `config.json`:** `~/.gemini/config/config.json` holds user settings, permission grants, and saved MCP state. Antigravity blocks agent access to that file, so `inspect-setup.py` inspects only customization directories on disk and prints a clear note about that boundary.
- **Version control without loose folders:** Dumping custom skills directly into `~/.gemini/config/skills/` leaves them outside git. Antigravity supports a global `~/.gemini/config/skills.json` file that registers external skill folders.

```json
{
  "entries": [
    {
      "path": "~/Documents/coding/dev-bootstrap/skills"
    },
    {
      "path": "~/Documents/coding/agent-skills/skills"
    }
  ]
}
```

Antigravity scans each path listed under `entries` one level deep for `<skill>/SKILL.md` files. Because `entries` accepts a list, I split personal and shareable skills cleanly across two repositories. Private workflow skills (`blog-editor`) stay in my private workstation bootstrap repository, while portable skills like `inspect-agy-setup` live publicly in [`tohweizhong/agent-skills`](https://github.com/tohweizhong/agent-skills). Tool-bundled skills like `stenopad` stay inside their own tool repository, and third-party skills like [`danyuchn/asd-ste100-skill`](https://github.com/danyuchn/asd-ste100-skill) stay as upstream git clones.

## Real Audit Results and Two Build Catches

Running `inspect-setup.py` on my own workstation gave a clear baseline in tokens:

```text
=== Antigravity Setup Audit (~/workspace) ===
Always-on Rules:        ~0 / 20,000 tok (0 file(s))
Always-on Skill Stubs:  ~577 / 20,000 tok (5 skill(s))
On-demand Skill Bodies: ~10,566 tok (0 tok until triggered)
Plugins: 1 | MCP Servers: 0 | Hooks: 0

[Skills (Always-on Stub -> On-demand Body)]
  - [global] asd-ste100: ~133 tok stub -> ~3,988 tok body
  - [global] stenopad: ~93 tok stub -> ~665 tok body
  - [global:skills.json] blog-editor: ~109 tok stub -> ~2,136 tok body
  - [global:skills.json] inspect-agy-setup: ~117 tok stub -> ~879 tok body
  - [global:plugin/gdrive] gdrive: ~125 tok stub -> ~2,898 tok body

[Declared JSON Configs]
  - ~/.gemini/config/skills.json

No token-bloat warnings detected.
```

Only `~577` tokens of user customizations load on every turn (under 3% of the `20,000`-token customization budget). The remaining `~10,566` tokens of skill instructions stay at zero tokens until needed.

Two small catches surfaced while building the auditor:

1. **Tokens, not raw bytes:** The first version printed byte counts next to token counts for rule files. Bytes add noise when you track context budgets. I simplified the output to token estimates (`~4 chars/token`) and kept byte checks only for the `24,000`-byte per-file cap.
2. **Supporting `skills.json` discovery:** Moving `blog-editor` and `inspect-agy-setup` into a separate git repository registered via `~/.gemini/config/skills.json` initially hid them from a plain directory scan. Adding a `scan_skills_json()` helper that resolves `entries`, `inherits`, `include_only`, and `exclude` restored full visibility and tagged those skills as `[global:skills.json]`.

## Practical Token-Conservation Habits

Four simple habits keep an Antigravity setup lean and cache-friendly:

- **Keep skill descriptions short:** A skill's `description` loads on every turn, so `inspect-setup.py` warns when any description exceeds `600` characters (`~150` tokens).
- **Move topic prose from rules into skills:** Keep `GEMINI.md` and `AGENTS.md` limited to true always-on invariants, and push procedure runbooks into on-demand skills.
- **Prune unused MCP servers:** Disable MCP servers you rarely invoke to shrink per-turn tool schemas and reduce reconnect cache drops.
- **Pair disk audits with live CLI tools:** Use `/context` (the CLI token breakdown grid) to inspect live session usage. Use `/compact` (history checkpointing) to summarize long sessions after a milestone.
