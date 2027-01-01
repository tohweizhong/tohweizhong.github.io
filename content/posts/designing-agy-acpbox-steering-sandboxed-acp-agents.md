---
title: "Designing agy-acpbox: Steering Sandboxed ACP Coding Agents from Antigravity"
date: 2027-01-01T14:10:00+08:00
location: "Singapore"
tags: ["antigravity", "go", "cli", "acp", "opencode", "pi"]
summary: "Why I tested acpx with OpenCode and Pi from Antigravity, why agent-side permissions failed, and how that motivated agy-acpbox in Go."
draft: false
---

Most tooling around the [Agent Client Protocol (ACP)](https://agentclientprotocol.com/) treats [Google Antigravity](https://antigravity.google/) as a worker inside another editor. Editors like [Zed](https://zed.dev/) and [JetBrains](https://www.jetbrains.com/) start `agy acp` as an ACP server and drive Antigravity from a side panel. I wanted the reverse architecture: Antigravity as the control plane that steers external ACP coding agents such as [OpenCode](https://github.com/anomalyco/opencode) and [Pi](https://pi.dev/).

Before I wrote any Go code, I tested an existing ACP CLI client from inside Antigravity against a scratch Go repository. That 30-minute test exposed a major security flaw in client-side permission flags and motivated the architecture of [**`agy-acpbox`**](https://github.com/tohweizhong/agy-acpbox).

## Flipping ACP so Antigravity is the Hub

Two open protocols now connect coding agents to external software:

- **[Model Context Protocol (MCP)](https://modelcontextprotocol.io/):** An open standard that connects an AI agent to external tools, files, and data sources.
- **Agent Client Protocol (ACP):** An open JSON-RPC 2.0 protocol over `stdio` that connects a host client to a stateful coding agent session.

Antigravity acts as an MCP client and as an ACP server (`agy acp`), not as an ACP client. OpenCode (`opencode acp`) and Pi (`pi-acp`) also act as ACP servers. Two ACP servers cannot talk directly without an ACP client in the middle.

```mermaid
flowchart TB
    subgraph Default["Default Ecosystem Role (Antigravity as Spoke)"]
        Editor["Zed / JetBrains (ACP Client)"]
        AgySpoke["agy acp (ACP Server)"]
        Editor -->|"ACP over stdio"| AgySpoke
    end

    subgraph Flipped["Hub Architecture (Antigravity as Control Plane)"]
        AgyHub["Antigravity (MCP Client / Shell Driver)"]
        Bridge["ACP Client Bridge (CLI or MCP Server)"]
        Workers["opencode acp / pi-acp (ACP Servers)"]
        AgyHub -->|"CLI or MCP"| Bridge
        Bridge -->|"ACP over stdio"| Workers
    end
```

Keeping Antigravity as the hub separates responsibilities cleanly. Antigravity owns planning, human review, Workspace tools, and governance. External ACP workers run open-weight or self-hosted models, handle second-opinion code reviews, and run parallel side-by-side bake-offs.

Because Antigravity runs unmodified and calls a local CLI or MCP tool, this flow stays inside Google's Antigravity terms of use. This local bridge never extracts consumer OAuth tokens and never turns Antigravity into a raw model proxy.

## Testing `acpx`, OpenCode, and Pi Before Writing Code

Instead of writing a Go ACP client blind, I tested [`acpx`](https://github.com/openclaw/acpx) (`0.28.0`) alongside OpenCode (`2.7.0`) and my installed Pi CLI. I chose `acpx` as the baseline because it is the most active headless ACP CLI client. It already supports persistent sessions, permission flags, and more than 60 agents, including OpenCode and Pi.

OpenCode is an open-source terminal coding agent that ships a native `opencode acp` server and built-in free models. Pi is a minimal, TypeScript-extensible terminal coding agent.

I created a throwaway Go package (`cache/cache.go`) with three deliberate bugs:

- Expired reads returned stale values instead of empty misses.
- `Len` still counted expired entries.
- Map access lacked a mutex for concurrent callers.

Then I ran four tests directly from Antigravity.

### What Worked Well in `acpx`

- **Fast read-only review:** A one-shot `acpx` call to `opencode` (`opencode/deepseek-v4.1-flash-free`) finished in `13` seconds and caught all three bugs.
- **Warm multi-turn steering:** Turn 1 ran in a persistent `acpx` session inside a `git worktree` and took `26` seconds. The worker fixed the bugs, wrote race tests, and passed `go test -race ./...`. Turn 2 asked for `ttl <= 0` handling on the same warm session and finished in `13` seconds without reading the files again.
- **Context control:** Passing `--suppress-reads` hid raw file contents from stdout so worker reads did not bloat Antigravity's context window. I covered why context budgets matter in [Auditing Always-On Context and Prompt Caching in Antigravity](/posts/auditing-always-on-context-and-prompt-caching-in-antigravity/).

### Four Surprises That Changed the Design

1. **`--approve-reads` did not stop writes or shell commands:** I ran `acpx --approve-reads` and asked OpenCode to create `forbidden.txt` and run `uname -a`. OpenCode created `forbidden.txt` and ran `uname -a` with exit code `0`. ACP `session/request_permission` callbacks are voluntary on the server side, so client-side flags do not form a security boundary.
2. **Antigravity's default sandbox could not run the workers:** `acpx`, OpenCode, and Pi all failed inside Antigravity's terminal sandbox. They write state under `$HOME` and require network access. Bypassing Antigravity's sandbox removes host protection, so the ACP runner must enforce its own OS sandbox.
3. **macOS [`sandbox-exec`](https://man.freebsd.org/cgi/man.cgi?query=sandbox-exec&apropos=0&sektion=0&manpath=macOS+14.3&arch=default) blocked both actions at the kernel:** `sandbox-exec` is macOS's built-in Seatbelt process sandbox. Wrapping `opencode acp` with `sandbox-exec` blocked writing `forbidden2.txt` and reading `~/.ssh`, even when OpenCode skipped ACP permission checks.
4. **`acpx compare` lacked directory isolation and Pi lacked standalone models:** `acpx compare` is a built-in subcommand that sends one prompt to multiple ACP agents and summarizes their outputs. It accepts one `--cwd` path, so parallel edit runs would collide in the same tree. Standalone `pi --list-models` also reported no models outside my separate gateway wrapper, whereas OpenCode worked immediately.

```mermaid
flowchart TB
    subgraph InAgySandbox["Path 1: Inside Antigravity Sandbox"]
        AgySbx["Antigravity Terminal Sandbox"]
        FailStart["Blocked on Startup (EPERM on $HOME + No Network)"]
        AgySbx --> FailStart
    end

    subgraph Unsandboxed["Path 2: Bypass Sandbox with --approve-reads"]
        Bypass1["Antigravity BypassSandbox"]
        Exposed["Host Exposed (opencode wrote forbidden.txt + ran uname -a)"]
        Bypass1 --> Exposed
    end

    subgraph OSSandbox["Path 3: Bypass Sandbox + OS Sandbox"]
        Bypass2["Antigravity BypassSandbox"]
        Kernel["sandbox-exec (macOS) / bwrap (Linux)"]
        Protected["Host Protected (Kernel blocked writes + ~/.ssh reads)"]
        Bypass2 --> Kernel
        Kernel --> Protected
    end
```

Here is the trimmed macOS Seatbelt profile that blocked writes and credential reads during the test:

```scheme
(version 1)
(allow default)

(deny file-read*
  (subpath "/path/to/home/.ssh")
  (subpath "/path/to/home/.config/gcloud")
  (subpath "/path/to/home/.aws")
  (subpath "/path/to/home/.gemini"))

(deny file-write*
  (subpath "/path/to/worktree"))
```

The first `deny` block hides sensitive credential directories from the worker process. The second `deny` block enforces a kernel-level read-only boundary on the target repository.

## Why Pure Go Instead of Wrapping Node and `acpx`

Uninstalling `acpx` removed `42` npm packages from my machine. Wrapping `acpx` in Go would still force every user to maintain [Node.js](https://nodejs.org/) 22 and npm alongside the CLI binary.

With [`coder/acp-go-sdk`](https://github.com/coder/acp-go-sdk) (Coder's typed Go SDK for ACP over `stdio`), a standalone Go binary removes Node.js from the core chain. Antigravity calls `acpbox`, and `acpbox` calls the native `opencode` binary directly. One static binary also makes enterprise audits and distribution simple.

## Architecture and Packaging Decisions

The architecture splits the Go core from the Antigravity integration layer so each piece stays small and testable.

```mermaid
flowchart TB
    subgraph ControlPlane["Control Plane"]
        User["User"]
        AGY["Antigravity (agy App / CLI + Plugin SKILL.md)"]
    end

    subgraph Core["acpbox Go Binary"]
        CLI["acpbox CLI (--json)"]
        Daemon["Local Unix-Socket Daemon"]
        Workspace["Workspace Manager (worktree / local clone)"]
        Policy["ACP Policy Engine + JSONL Audit Log"]
    end

    subgraph Isolation["OS Sandbox and Host Proxy"]
        Sandbox["OS Sandbox (sandbox-exec / bwrap)"]
        Proxy["Host LLM Egress Proxy"]
    end

    subgraph Workers["External ACP Workers"]
        OpenCode["opencode acp (Slot A)"]
        Pi["pi-acp (Slot B)"]
    end

    User --> AGY
    AGY --> CLI
    CLI --> Daemon
    Daemon --> Workspace
    Daemon --> Policy
    Workspace --> Sandbox
    Policy --> Sandbox
    Sandbox --> OpenCode
    Sandbox --> Pi
    Proxy --> OpenCode
    Proxy --> Pi
```

### CLI Plus Antigravity Plugin Over MCP-First

MCP tool calls are synchronous request-response calls that risk timing out during 5-minute coding turns. By contrast, Antigravity's terminal tool backgrounds long commands automatically, streams output, and wakes the agent when the process exits.

I chose a `--json` CLI paired with an Antigravity Plugin (`plugin.json` and `skills/acpbox/SKILL.md`), following the same pattern I used in [Shipping Stenopad v0.1.0](/posts/shipping-stenopad-v0-1-0/).

```bash
acpbox start --agent opencode --isolation clone --sandbox os --policy workspace --json
acpbox prompt <session-id> "Refactor the cache layer and run go test -race ./..." --json
acpbox diff <session-id>
acpbox bakeoff --agents opencode,pi --prompt "Add TTL support with tests" --sandbox os
acpbox apply <session-id>
acpbox stop <session-id>
```

I intentionally skipped a dedicated custom subagent (`agents/<name>.md`) in v1. Calling `acpbox` directly from the main Antigravity session avoids an extra model hop, extra latency, and prompt distortion. Keeping the Go core decoupled still allows adding `acpbox serve-mcp` and an interactive Antigravity MCP App side pane later inside the same plugin.

### `git worktree` Versus `git clone --local`

A [`git worktree`](https://git-scm.com/docs/git-worktree) checks out a second branch in a separate folder while sharing one `.git` object store. That makes parallel edits fast, but a worktree is not a security boundary.

Every worktree stores a `.git` file that points back to the main repository's `.git` folder. Exposing the parent `.git` folder inside a sandbox breaks filesystem isolation because `.git/hooks` becomes writable. Hiding the parent `.git` folder breaks `git status` and `git diff` inside the worker.

For strictly sandboxed runs and side-by-side bake-offs, `acpbox` defaults to [`git clone --local --no-hardlinks`](https://git-scm.com/docs/git-clone) `<repo> <tempdir>`. A local clone runs offline in milliseconds, keeps a self-contained `.git` folder, and lets Antigravity compare diffs via `git fetch <tempdir> HEAD`.

```mermaid
flowchart TB
    subgraph Worktree["git worktree (Shared .git Metadata)"]
        WTDir["Worktree Folder (.git file pointer)"]
        MainWT["Main Repo (.git/ + hooks)"]
        WTDir -->|"points back to parent"| MainWT
    end

    subgraph LocalClone["git clone --local --no-hardlinks (Isolated)"]
        MainLC["Main Repo (.git/)"]
        CloneA["Bake-Off Slot A (own .git/)"]
        CloneB["Bake-Off Slot B (own .git/)"]
        MainLC -.->|"offline copy at start"| CloneA
        MainLC -.->|"offline copy at start"| CloneB
    end
```

### Three-Tier Sandboxing with `bwrap` and a Host Proxy

On Linux, `acpbox` uses [Bubblewrap (`bwrap`)](https://github.com/containers/bubblewrap), an unprivileged sandboxing utility built on Linux kernel namespaces. Unlike [Docker](https://www.docker.com/), `bwrap` needs no daemon and no container image.

```bash
bwrap \
  --unshare-all \
  --die-with-parent \
  --ro-bind /usr /usr \
  --ro-bind /bin /bin \
  --ro-bind /lib /lib \
  --ro-bind /etc /etc \
  --dev /dev \
  --proc /proc \
  --tmpfs /tmp \
  --tmpfs "$HOME" \
  --bind /tmp/bakeoff-a /work \
  --chdir /work \
  opencode acp
```

Two flags matter most here:

- **`--tmpfs "$HOME"`:** Mounts an empty fake home directory so SSH keys and cloud credentials vanish by default.
- **`--die-with-parent`:** Tells the kernel to stop the entire worker process tree if the parent daemon exits.

Because `--unshare-all` cuts network access, Phase 3 adds a host-side LLM egress proxy over a bind-mounted Unix socket. The proxy forwards requests only to approved model endpoints and injects API keys on the host so the worker never sees credentials in `env`.

```mermaid
sequenceDiagram
    participant AGY as Antigravity (agy)
    participant Daemon as acpbox Daemon (Host)
    participant Worker as opencode acp (bwrap --unshare-net)
    participant Proxy as Host LLM Egress Proxy
    participant LLM as Approved Model Endpoint

    AGY->>Daemon: acpbox prompt session-1 "Fix cache"
    Daemon->>Worker: ACP session/prompt (stdio)
    Worker->>Proxy: Model request over Unix socket (no API key)
    Proxy->>LLM: HTTPS request + injected auth header
    LLM-->>Proxy: Model response
    Proxy-->>Worker: Streamed response
    Worker-->>Daemon: ACP session/update + end_turn
    Daemon-->>AGY: Clean summary + diff stat
```

### Enterprise Antigravity Plugin Governance

In enterprise deployments, administrators govern Antigravity plugins via the Gemini Admin Console, Google Cloud Console, or MDM `admin_settings.json` files. Organizations often block the public Marketplace (`marketplaceDisabled: true`) while allowing internal plugins (`pluginsDisabled: false`).

Packaging `acpbox`'s skill inside an internal Git repository or workspace `.agents/plugins/` folder works without public Marketplace access. Sensitive repositories can also opt out with one line in `.agents/plugins.json`.

## Building in a Remote Antigravity Project and Cross-Platform CI

After I pushed `docs/DESIGN.md` to `agy-acpbox`, I moved Phase 1 development into a Remote Antigravity project instead of running builds on my personal Intel Mac. Remote Agents run in Google-managed Linux cloud sandboxes that stay active even when a laptop sleeps.

![Antigravity Create Project dialog showing the Remote tab and GitHub resource option](/images/antigravity-remote-project-modal.jpg)

Antigravity's Remote sandboxes use a **Network Secrets** egress proxy that injects credentials at the proxy edge instead of placing raw keys inside container environment variables. That architecture matches the host-proxy model in `acpbox` Phase 3.

Remote builds still leave two platform gaps: macOS `sandbox-exec` does not exist on Linux, and nested cloud containers sometimes restrict `bwrap` user namespaces. To cover both targets, `acpbox` tests use an offline Go fake ACP server for fast `go test -race ./...` runs. Once Phase 1 merges to `main`, I will add a [GitHub Actions](https://github.com/features/actions) workflow on `ubuntu-latest` and `macos-latest`. That workflow builds on [First-Time Go DevOps: GitHub Actions CI, GoReleaser, Dependabot, and Git Email Privacy](/posts/github-actions-ci-goreleaser-go-cli/) and runs real `bwrap` and `sandbox-exec` tests.

## Learnings and Next Steps

Testing `acpx` before writing Go saved weeks of guesswork. The test proved that ACP multi-turn steering works fast in practice. It also proved that agent-side permission flags cannot protect a developer machine on their own.

Those findings informed the design and value proposition of `agy-acpbox`. Instead of rebuilding generic ACP session plumbing, the Go binary focuses on mandatory OS sandboxing, isolated local-clone bake-offs, and Antigravity plugin governance.

Next, the Remote Antigravity session builds Phase 1 (`internal/acp`, the Unix-socket daemon, policy engine, audit logs, and offline fake-agent tests). After Phase 1 lands, I will add the dual-OS GitHub Actions matrix and check `sandbox-exec` with live `opencode acp` runs on macOS. A follow-up post will cover the Phase 1 Go implementation, live sandbox results, and the GitHub Actions CI run.
