---
title: "Shipping Stenopad v0.1.0: A Local 2-Pane Desk for Humans and AI Harnesses"
date: 2026-12-27T21:45:00+08:00
location: "Singapore"
tags: ["go", "cli", "antigravity"]
summary: "How I built, chose Go for, and dogfooded Stenopad v0.1.0, a Unix-style browser notepad with live sync and an AI harness CLI."
draft: false
---

I kept dozens of Chrome tabs open for weeks because I wanted to read them later. At the same time, my AI coding agents worked inside short-lived chat threads instead of on a shared scratchpad. I built **[Stenopad](https://github.com/tohweizhong/stenopad)** (`steno`) to solve both problems with one local tool.

![Stenopad two-pane browser workspace showing Markdown todos on the left and saved link chips on the right](/images/stenopad-v0-1-0.png)

## Unix Philosophy and What Makes Stenopad Different

Most note apps grow into nested wikis, and most tab managers ignore notes and terminals. Stenopad follows three Unix principles to stay focused as an active desk:

- **Do one thing well:** Stenopad is a 2-pane working desk inspired by a physical steno pad. It does not include a wiki tree, a database, or an embedded AI chat sidebar.
- **Use plain text as the interface:** Every tab in the browser is literally one UTF-8 Markdown file with YAML frontmatter in `~/.stenopad/tabs/<slug>.md`. Those files are the tabs themselves, so both humans and tools read the same source of truth.
- **Compose with external tools:** Every tab is a plain file. Any AI harness (Antigravity, Claude Code, Codex, or Cursor) works with Stenopad through the `steno` CLI and a bundled `SKILL.md`.

```mermaid
flowchart TB
    subgraph WebPath["Browser Workflow"]
        Human["Human"]
        Browser["Browser UI (127.0.0.1:7337)"]
        Server["steno open (Go Server)"]
        Human --> Browser
        Browser <-->|"HTTP JSON + SSE"| Server
    end

    subgraph CLIPath["Agent and Terminal Workflow"]
        Harness["AI Harness / Terminal"]
        CLI["steno CLI"]
        Harness --> CLI
    end

    Files["Tab Files (~/.stenopad/tabs/*.md)"]

    Server -->|"atomic rename"| Files
    Files -.->|"fsnotify (100ms)"| Server
    CLI -->|"atomic read / write"| Files
```

The browser connects to `steno open` over `127.0.0.1:7337` and receives live updates through Server-Sent Events (SSE). The other CLI commands (`steno tabs`, `steno read`, `steno append`, `steno link`) read and write the tab files directly without requiring `steno open` to run. When `steno open` runs, its watcher detects those file changes and updates the open browser tab in under one second.

## Key Features in v0.1.0

- **Two-pane steno-pad layout:** Chrome-style tabs sit across the top. A Markdown editor sits on the left, a vertical rule divides the sheet, and two inputs plus clickable link chips sit on the right.
- **Vim-style keyboard navigation:** Stenopad opens in Preview mode by default so you can read immediately. Press `1`–`9` and `0` to switch tabs, press `e` to edit, and press `esc` to save and return to Preview.
- **Clickable Preview checkboxes:** Clicking `- [ ]` or `- [x]` in Preview mode toggles the underlying Markdown line and saves automatically.
- **Safe close modal and live conflict protection:** Clicking `×` on a tab asks whether to archive it or delete it permanently. External CLI edits never overwrite unsaved browser typing.
- **Built-in AI skill installer:** Running `steno install-skill` writes the embedded `SKILL.md` directly into supported AI harness folders without cloning the repository.

## Why Go, and First-Time OSS Learnings

I compared TypeScript (Node and Bun), Python (`uv`), Rust, C, and Go before writing code. TypeScript offered one language across backend and frontend, and Rust offered tiny native binaries. Go hit the best balance for a solo side project. It gives fast compile times, a strong standard library (`net/http`, `embed`, `flag`), and only two external modules (`yaml.v3` and `fsnotify`). The build produces one 12 MB executable with zero runtime dependencies. Go also transfers directly to cloud-native services like Cloud Run if Stenopad ever adds hosted sync.

Building and packaging `v0.1.0` as my first open-source tool taught me four practical lessons:

- **`//go:embed` plus `os.DirFS` for fast frontend iteration:** In production, `steno` serves the vanilla HTML/CSS/JS assets embedded inside the binary with zero Node build pipeline. In development, setting `STENOPAD_DEV_WEB=internal/web/assets` swaps the same `fs.FS` handler to `os.DirFS`, so UI edits appear on `Cmd+R` without rebuilding Go.
- **Cross-compiled releases with GoReleaser:** With `CGO_ENABLED=0`, a single Linux GitHub Actions runner builds macOS, Linux, and Windows binaries whenever I push a version tag (`v0.1.0`). I wrote a [companion DevOps post](/posts/github-actions-ci-goreleaser-go-cli/) covering the full GitHub Actions CI, GoReleaser, Dependabot, and Git email privacy pipeline.
- **First-user onboarding matters early:** Switching `go.mod` to `github.com/tohweizhong/stenopad`, adding an MIT `LICENSE`, and embedding `SKILL.md` for `steno install-skill` turned a multi-step clone-and-build flow into a two-command install.
- **Test releases while private:** Cutting `v0.1.0` on a private GitHub repository tested CI and GoReleaser end to end before flipping the repository public.

## Building with Spec Kit

Before writing Go code, I used [GitHub Spec Kit](https://github.com/github/spec-kit) (`specify init --here --integration agy`) to structure `v0.1.0`:

1. **Constitution:** Locked in six rules covering plain-text storage, atomic writes, loopback-only binding, minimal dependencies, and race-detector tests.
2. **Specification and clarification:** Resolved five design questions before coding, including foreground server reuse on port `7337` and clickable Preview checkboxes.
3. **Plan, analysis, and tasks:** Generated API and CLI contracts, caught seven small gaps with read-only analysis, and completed 36 ordered tasks tested by `go test -race ./...` and `node --test`.

Listing 100 active tabs with `steno tabs --json` completed in 36 milliseconds under the Go race detector.

## Five Real Bugs Caught During Dogfooding

Using the tool for one hour uncovered bugs that upfront planning missed.

### 1. The CLI flag parser rejected Markdown checkboxes

Running `steno append gpu-research "- [ ] Benchmark vLLM"` failed with exit code 2 (`unknown flag`). The parser treated any argument starting with `-` as a CLI flag.

I fixed `isFlagToken` so a token counts as a flag only when it contains no whitespace and starts with a letter after `-` or `--`. Markdown bullets like `- [ ] item` now pass as plain text.

### 2. Pressing `e` to edit inserted a stray letter

Browser testing caught a subtle bug in the Vim shortcut. Focusing `<textarea>` synchronously inside `keydown` let the `e` keystroke land inside the note text.

Deferring `editor.focus()` inside `requestAnimationFrame()` fixed the leak immediately.

### 3. Mismatched filenames confused both humans and agents

Initially, I kept `.md` filenames fixed when renaming a tab title. Ten minutes into real use, my **Main** tab still lived at `welcome.md`, and a renamed **Research** tab lived at `untitled.md`. Watching an AI harness run `steno read untitled --json` broke the mental model that each file is the tab.

I updated `Store.Update` to write the new `<slug>.md` atomically before deleting the old file, appending `-2` on collision. Renaming a tab now keeps the title and filename aligned.

### 4. A symlinked binary failed inside another workspace sandbox

I first installed `steno` globally by symlinking `~/.local/bin/steno` into the `stenopad` repository. When an AI agent in another workspace ran `steno`, the sandbox blocked execution with `operation not permitted` because the symlink pointed into another project folder.

Copying the standalone binary directly into `~/.local/bin/steno` resolved the cross-workspace block.

### 5. Dev-mode asset reload hid a stale backend route

After adding permanent tab deletion (`DELETE /api/tabs/{slug}` and a **Delete** button in the close modal), clicking **Delete** did nothing. Because `STENOPAD_DEV_WEB` hot-reloads only HTML, CSS, and JS, `Cmd+R` loaded the new button against the older running Go server, which returned `405`.

Restarting `steno open` enabled the route, and I updated `app.js` to show failed delete or archive errors in the status bar instead of returning silently.

## What Next

Stenopad `v0.1.0` now runs daily on my laptop. Next, I will dogfood `v0.1.0` for a few days before deciding whether background daemon mode or drag-and-drop tab ordering earns `v0.2.0`.
