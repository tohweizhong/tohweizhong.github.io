---
title: "Hardening agy-acpbox: Building and Red-Teaming a Go Agent Sandbox with AI Swarms"
date: 2027-01-02T09:30:00+08:00
location: "Singapore"
tags: ["antigravity", "go", "cli", "acp", "github-actions", "devops"]
summary: "How I built agy-acpbox in Go, ran three AI red-team rounds across 62 issues and PRs, and spotted the audit fatigue inflection point."
draft: false
---

In [Designing agy-acpbox: Steering Sandboxed ACP Coding Agents from Antigravity](/posts/designing-agy-acpbox-steering-sandboxed-acp-agents/), I tested agent-side permission flags and wrote `docs/DESIGN.md` before writing Go code. That post ended right as a Remote Antigravity session prepared to build Phase 1.

In one day of Remote development, [**`agy-acpbox`**](https://github.com/tohweizhong/agy-acpbox) went from an empty Go module to 62 pull requests and GitHub issues. Along the way, I tested the sandbox with three adversarial AI audit rounds and seven real ACP coding agents. Those audits exposed real OS sandbox escapes, daemon crashes, and tool quirks before `v0.1.0`. They also taught me how to recognize the "audit fatigue" inflection point so a project actually ships.

## Shipping Phases 1 to 3 in Pure Go

The core CLI landed across three phases with one external Go dependency, [`coder/acp-go-sdk`](https://github.com/coder/acp-go-sdk) (Coder's typed Go client for the Agent Client Protocol over `stdio`). Removing Node.js from the runner kept the binary small and cross-compilable across Linux and macOS (`amd64` and `arm64`).

Each phase added one concrete layer:

1. **Phase 1 (Core ACP and Daemon):** Added the `acpbox` CLI (`start`, `prompt`, `sessions`, `stop` with `--json`) and a warm Unix-socket daemon with idle TTL. It also added the permission policy engine, JSONL audit logs, an offline fake ACP agent, and an initial Antigravity plugin bundle.
2. **Phase 2 (Isolation and Compete Mode):** Added `git clone --local` and `git worktree` workspaces, `diff` and `apply` subcommands, `--allow-cmd` allowlists, and parallel `compete` runs across multiple agents.
3. **Phase 3 (OS Sandboxing and Host Proxy):** Added kernel sandboxing with [Bubblewrap (`bwrap`)](https://github.com/containers/bubblewrap) on Linux and [`sandbox-exec`](https://man.freebsd.org/cgi/man.cgi?query=sandbox-exec&apropos=0&sektion=0&manpath=macOS+14.3&arch=default) on macOS. A host-side LLM egress proxy injects API keys outside the worker process.

Dual-OS [GitHub Actions](https://github.com/features/actions) workflows run live `bwrap` and `sandbox-exec` tests on `ubuntu-latest` and `macos-latest`. That setup extends the Go CI layout from [First-Time Go DevOps: GitHub Actions CI, GoReleaser, Dependabot, and Git Email Privacy](/posts/github-actions-ci-goreleaser-go-cli/).

```mermaid
flowchart TB
    subgraph Host["Host Control Plane"]
        CLI["acpbox CLI (Trusted Caller)"]
        Daemon["Unix-Socket Daemon (0600 + Bearer Token)"]
        Proxy["Host Egress Proxy (Injects API Keys)"]
        CLI --> Daemon
    end

    subgraph Sandbox["OS Sandbox (bwrap / sandbox-exec)"]
        Shadow["Shadowed /tmp, $HOME, /var/tmp, /run"]
        GitRO["Workspace RW + .git RO"]
        Worker["Untrusted ACP Worker (opencode / pi)"]
        Shadow --> Worker
        GitRO --> Worker
    end

    Daemon -->|"ACP over stdio"| Worker
    Worker -->|"Unix Socket or /t/token Loopback"| Proxy
    Proxy -->|"HTTPS + Real Host Key"| Upstream["Pinned LLM API Upstream"]
```

## Design and Packaging Decisions

Several choices came from deliberate scope trade-offs rather than bugs:

- **Renaming `bakeoff` to `compete` and targeting Linux plus macOS only:** `compete` reads clearly in CLI help and JSON output. Dropping Windows kept OS sandboxing focused on native Linux namespaces and macOS Seatbelt without a third security model.
- **Strict environment allowlisting over denylisting:** Under `--sandbox os`, `acpbox` builds the worker environment from an explicit allowlist (`allowlistSandboxEnv`) plus opt-in `--env-pass` keys. Ambient shell secrets such as `AWS_SECRET_ACCESS_KEY` or `GITHUB_TOKEN` never enter the sandbox.
- **Offline `acpbox-proxy` config scaffolding for OpenCode and Pi:** [OpenCode](https://github.com/anomalyco/opencode) is an open-source terminal coding agent with native `opencode acp`. [Pi](https://pi.dev/) is a minimal TypeScript coding agent paired with `pi-acp`. Both run inside an empty ephemeral `$HOME` with no direct internet. Writing a custom `acpbox-proxy` provider entry with explicit model definitions keeps both agents offline-safe.
- **Layered static and agentic security CI:** The security workflow pairs [`golangci-lint`](https://golangci-lint.run/) (a Go meta-linter) with [`govulncheck`](https://pkg.go.dev/golang.org/x/vuln/cmd/govulncheck) (Go's call-graph vulnerability scanner) and four native Go fuzzers. It also runs [CodeQL](https://codeql.github.com/) (GitHub's semantic dataflow analyzer) and [Semgrep](https://semgrep.dev/) (a pattern-based static analyzer) with custom invariant rules. A separate workflow runs the workspace red-team skill (`.agents/skills/acpbox-redteam/SKILL.md`) via the [Antigravity Python SDK](https://github.com/google-antigravity/antigravity-sdk-python) (Google's Python library for programmatic Antigravity agents). That layout matches [Managing Agent Skills Across Local, Remote, and Multi-Harness Runtimes](/posts/managing-agent-skills-across-local-and-remote-runtimes/).
- **Choosing `/swarm` over `/teamwork` for parallel bug fixes:** Antigravity offers multiple multi-agent [slash commands](https://antigravity.google/docs/slash-commands/). [`/teamwork`](https://antigravity.google/docs/teamwork/) runs a scoping interview and milestone gates for multi-day projects. `/swarm` starts immediately with named workers and a verifier on one shared board. For 17 well-scoped security issues across four disjoint Go package groups, `/swarm` ran four parallel fix workers plus a `@verifier` agent with zero file overlap.

```mermaid
flowchart TB
    Coord["Coordinator (Splits 17 Issues)"]
    W1["sandbox-proxy (internal/sandbox, proxy)"]
    W2["policy (internal/policy)"]
    W3["daemon-workspace-cli (daemon, acp, workspace, cli)"]
    W4["ci-security (.github, .semgrep)"]
    Ver["@verifier (Detached Worktree Audit)"]
    PRs["4 Separate PRs to main"]

    Coord --> W1
    Coord --> W2
    Coord --> W3
    Coord --> W4
    W1 --> Ver
    W2 --> Ver
    W3 --> Ver
    W4 --> Ver
    Ver -->|"Caught Linux .git/commondir Bypass"| W1
    Ver --> PRs
```

During that swarm run, `@verifier` tested `sandbox-proxy`'s branch live and found a real Linux `.git/commondir` bypass before any PR opened. The `sandbox-proxy` worker fixed it within minutes, and `@verifier` checked all four slices again before opening PRs `#52` through `#55`.

## Real Bugs, Sandbox Escapes, and CI Surprises

Three audit rounds surfaced bugs that ordinary unit tests never caught.

### 1. Host-Tool Poisoning and `.git` Bypass Chains (`#23`, `#38`, `#46`)

Sandboxing the agent did not protect the host when `acpbox diff` ran host `git` inside the worker's clone. A sandboxed worker could write malicious `core.fsmonitor` or `diff.external` entries into `.git/config`, causing host `git diff` to run arbitrary code outside the sandbox.

Even after I moved `Workspace.Diff` to a host-owned ephemeral `GIT_DIR` and mounted `.git/config` and `.git/hooks` read-only, Round 2 found three bypasses:

- **Directory rename:** Because `.git` itself was not a mountpoint, `rename(".git", ...)` let a worker replace `.git/config` and `.git/hooks`.
- **Absent `.git/commondir`:** Mounting `.git` writable let a worker create `.git/commondir` pointing to a bare repository inside the workspace, redirecting host `git` config loading.
- **Symlink and TOCTOU races:** `Workspace.Apply` accepted mode `120000` symlinks pointing outside the source repository, and host `git add -A` raced a live worker swapping files to symlinks.

On Linux, mounting the entire `.git` directory or gitfile strictly read-only closed the rename and `commondir` gaps at once:

```go
dotGit := filepath.Join(wsDir, ".git")
if info, lErr := os.Lstat(dotGit); lErr == nil {
    switch {
    case info.Mode()&os.ModeSymlink != 0:
        return WrappedCommand{}, fmt.Errorf("refusing writable OS sandbox: workspace .git %q is a symlink", dotGit)
    case info.Mode().IsRegular(), info.IsDir():
        args = append(args, "--ro-bind", dotGit, dotGit)
    }
}
```

For `Workspace.Diff`, snapshotting workspace files through Go 1.24's [`os.OpenRoot`](https://pkg.go.dev/os#OpenRoot) (a root-confined directory handle that rejects symlink escapes) before running `git add -A` closed the live TOCTOU window.

### 2. Linux `AF_UNIX` Escape Outside `/tmp` and `$HOME` (`#35`)

Bubblewrap's `--unshare-net` isolates TCP, UDP, and abstract Unix sockets, not pathname [`AF_UNIX`](https://man7.org/linux/man-pages/man7/unix.7.html) (local filesystem-addressed Unix domain sockets). Because `bwrap` mounted `--ro-bind / /` and only shadowed `/tmp` and `$HOME`, a worker under `--sandbox os --net none` could still call `connect(2)` on user-owned sockets under `/run/user/$UID` (D-Bus, systemd, SSH agents, container runtimes) or `/var/tmp`.

Shadowing `/var/tmp`, `/run`, `/run/user`, and `XDG_RUNTIME_DIR` with `--tmpfs` blocked the escape. Under `--net host`, `bwrap_linux.go` selectively re-binds only the resolved regular file behind `/etc/resolv.conf` so DNS still works without exposing `/run` sockets.

### 3. macOS Seatbelt Regex and IPC Surprises (`#22`, `#36`)

Live `macos-latest` CI runs caught two Seatbelt pitfalls:

- **Trailing dash in `libsandbox` regexes:** Apple's Seatbelt parser rejected `[a-zA-Z0-9_.-]+$` with exit code `65` (`unterminated bracket expression`) because it parsed a trailing `-` as a range operator. Rewriting the `/bin/sh` heredoc pattern to `^/private/tmp/sh-thd\.[^/]+$` fixed it.
- **Open IPC under `(allow default)`:** Restricting only filesystem and network operations left `lsopen`, `appleevent-send`, `process-info*` (which allows reading sibling environment variables via `KERN_PROCARGS2`), and sensitive Mach services (LaunchServices, Keychain, pasteboard) open. Adding explicit SBPL `deny` rules with `(allow process-info* (target same-sandbox))` sealed those gaps and passed live on `macos-latest`.

### 4. Proxy Smuggling, Placeholder Leaks, and a Daemon `SIGSEGV` (`#37`, `#39`, `#58`)

Three protocol-level bugs appeared under adversarial testing:

- **Opaque URL smuggling (`#37`):** On the Linux Unix-socket proxy, an opaque request target (`r.URL.Opaque != ""`) bypassed path-traversal checks. That let a worker escape a pinned upstream base path with the host `Authorization` header attached. Rejecting non-origin-form requests with `400 Bad Request` and clearing `pr.Out.URL.Opaque` closed the gap.
- **Placeholder auth header leaks (`#58`):** `ReverseProxy.Rewrite` only removed `Authorization` and the active auth header. When Pi sent `x-api-key: acpbox-proxy-managed` toward a Bearer-authenticated OpenRouter upstream, the dummy header passed through unstripped. Stripping `Authorization`, `x-api-key`, `x-goog-api-key`, and `authHeader` unconditionally stopped the leak.
- **Worker-triggered daemon `SIGSEGV` (`#39`):** An untrusted worker pipelining `session/request_permission` callbacks concurrently with `session/prompt` completion raced `net/http` recycling the response `bufio.Writer`, crashing the host daemon with a `SIGSEGV`. Guarding `writeFrame` with a locked `streamClosed` flag and waiting on a turn-scoped `emitWG` `sync.WaitGroup` fixed the crash under `-race`.

### 5. The CodeQL Trust-Boundary Trap (`#31`, `#34`, `#50`)

After enabling CodeQL via [`github/codeql-action`](https://github.com/github/codeql-action) (`upload: never` so SARIF gating works without GitHub Advanced Security), `push` runs on `main` failed on 13 `go/path-injection` and `go/command-injection` warnings. All 13 traced from `internal/daemon/server.go`, which uses `net/http` over a `0600` Unix socket as a local CLI RPC transport.

My first fix added a `.github/codeql/codeql-config.yml` excluding those two rules globally. On second thought, that was a mistake. `acpbox` runs two `net/http` servers with opposite trust boundaries:

- `internal/daemon/server.go` accepts trusted local CLI calls.
- `internal/proxy/proxy.go` accepts untrusted requests from the sandboxed agent.

Excluding `go/path-injection` and `go/command-injection` globally blinded CodeQL to real sandbox escapes entering `internal/proxy/`. I removed the global exclusion and restored full `security-extended` queries. Then I added a fail-closed SARIF `jq` gate in `.github/workflows/security.yml` alongside [`actions/checkout`](https://github.com/actions/checkout) (checks out repository code) and [`actions/setup-go`](https://github.com/actions/setup-go) (installs the Go toolchain):

```yaml
- name: Check CodeQL SARIF results
  run: |
    jq_filter='
      def is_daemon_rpc_taint:
        ((.ruleId == "go/path-injection") or (.ruleId == "go/command-injection"))
        and ((.codeFlows | type) == "array")
        and ((.codeFlows | length) > 0)
        and (
          .codeFlows | all(
            .threadFlows | all(
              (.locations[0].location.physicalLocation.artifactLocation.uri // "")
                == "internal/daemon/server.go"
            )
          )
        );
    '
```

That filter ignores a path or command taint alert only when every SARIF `codeFlows` source starts in `internal/daemon/server.go`. Any alert with a missing flow, a mixed flow, or a source inside `internal/proxy/` fails CI immediately.

Alongside CodeQL, `.semgrep/acpbox.yml` enforces six repo-specific invariants such as banning raw `os.Environ()` inside OS sandbox wrappers:

```yaml
rules:
  - id: acpbox-no-filter-env-in-os-sandbox
    languages: [go]
    severity: ERROR
    paths:
      include:
        - internal/sandbox/bwrap_linux.go
        - internal/sandbox/seatbelt_darwin.go
    pattern-either:
      - pattern: filterAndOverlayEnv(...)
      - pattern: os.Environ()
```

### 6. Real-World OpenCode and Pi Sandbox Quirks (`#30`, `#57`, `#59`)

Running real agents inside an offline ephemeral `$HOME` broke three assumptions:

- **OpenCode hung on built-in provider IDs (`#30`):** When `opencode.json` used `"openrouter"`, OpenCode `1.19.6` tried to fetch `models.opencode.ai/api.json` inside `--unshare-net` and timed out with zero proxy requests. Scaffolding under a non-builtin key (`acpbox-proxy`) with explicit `npm` and `models` entries fixed it.
- **Pi hit built-in OpenRouter catalog mismatches (`#57`):** [OpenRouter](https://openrouter.ai/) is a unified API gateway for LLM providers. Using `"openrouter"` in `models.json` caused Pi `1.12.0` to fall back to `moonshotai/kimi-k2.7-code` for unlisted models. For Claude models, Pi sent `POST /v1/v1/messages` instead of `/v1/chat/completions`. Moving Pi onto the same `acpbox-proxy` pattern with explicit wire APIs resolved both failures.
- **Hidden `~/.nvm` `node_modules` broke JS CLIs (`#59`):** Re-exposing only the resolved entrypoint `.js` file caused `ERR_MODULE_NOT_FOUND` for `pi-acp` installed under `~/.nvm` or `~/.npm-global`. Automatically exposing the containing `node_modules` directory (and hidden `node` binary) read-only while enforcing `deniedPaths` exclusions fixed Node-based ACP CLIs without manual `--sandbox-ro` flags.

## The "Audit Fatigue" Inflection Point

Running three audit rounds in one day felt endless at first. Every run returned another batch of tickets, so my gut reaction was that the sandbox was still fragile.

Looking at the severity curve told a different story:

```mermaid
flowchart TB
    R1["Round 1 (#23-#25): Core Boundaries - Git RCE, Env Leaks, Proxy Auth"]
    R2["Round 2 (#35-#50): Deep Hardening - Linux AF_UNIX, Seatbelt IPC, Daemon Races"]
    R3["Round 3 (#57-#61): 7 Real Agents - 0 Escapes, Pi/Node UX, Feature Wishes"]
    Ship["Inflection Point: 0 Open Core Bugs -> Stop Auditing, Ship v0.1.0"]

    R1 --> R2
    R2 --> R3
    R3 --> Ship
```

Two dynamics explain why this happens on systems projects:

1. **OS sandboxing has deep edge cases:** Pathname `AF_UNIX`, `.git/commondir`, `setsid` grandchildren holding stderr pipes open, and APFS case-insensitivity are classic Unix traps. Most projects never look for them.
2. **AI swarms compress months of discovery into hours:** Tickets that normally trickle in over a year of user reports arrive in one afternoon.

Once you seal the core boundaries, asking an AI swarm to find more issues still produces a long ticket list. The mix shifts quietly from sandbox escapes to P2 polish and feature requests (`#60` heterogeneous multi-protocol `compete` configs and `#61` five extra agent presets). That shift is the **audit fatigue inflection point**: ticket volume stays high even after actual risk drops near zero.

## Learnings and Next Steps

Three lessons stood out from building and hardening `agy-acpbox`:

- **Separate trusted and untrusted `net/http` boundaries:** Never silence taint rules globally when one binary serves both a local CLI and an untrusted worker.
- **Pair `/swarm` workers with an independent `@verifier`:** A separate agent running live PoCs in detached worktrees caught a Linux `.git/commondir` escape before any PR opened.
- **Set an explicit exit bar for audits:** When a full round against real agents finds zero P0/P1 bugs for `opencode` and `pi`, stop auditing and ship.

On `main` (`2c79724`), `agy-acpbox` now has zero open bugs for `opencode` and `pi`, with all eight CI jobs and all three Security jobs passing across Linux and macOS. Extra agent presets (`#61`) and per-competitor proxy configs (`#60`) stay deferred until after `v0.1.0`. Next, I will run a final local macOS smoke test with real `opencode` and `pi` sessions, make the repository public, and cut `v0.1.0`. A follow-up post will cover that release and real-world usage.
