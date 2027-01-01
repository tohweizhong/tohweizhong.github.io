---
title: "First-Time Go DevOps: GitHub Actions CI, GoReleaser, Dependabot, and Git Email Privacy"
date: 2026-12-27T21:50:00+08:00
location: "Singapore"
tags: ["devops", "github-actions", "go", "cli"]
summary: "Walkthrough of CI, GoReleaser cross-compilation, govulncheck, Dependabot, and Git email privacy from shipping my first Go CLI release."
draft: false
---

While preparing **[Stenopad](https://github.com/tohweizhong/stenopad)** ([v0.1.0 build log](/posts/shipping-stenopad-v0-1-0/)) as my first open-source Go project, I built a small DevOps pipeline from scratch on GitHub. This post walks through the exact YAML files I wrote, why each piece exists, and the email privacy surprise I caught before publishing.

## Pipeline Overview

Two GitHub Actions workflows and one Dependabot file handle testing, dependency updates, and multi-platform binary releases.

```mermaid
flowchart TD
    Push["git push origin main / PR"] --> CI["CI Workflow (ci.yml)"]
    CI --> Linux["ubuntu-latest: gofmt, vet, govulncheck, test -race, node --test"]
    CI --> Mac["macos-latest: gofmt, vet, test -race, node --test"]
    Tag["git tag v0.1.0 && git push origin v0.1.0"] --> Release["Release Workflow (release.yml)"]
    Release --> GR["GoReleaser (ubuntu-latest, CGO_ENABLED=0)"]
    GR --> Binaries["GitHub Releases: darwin, linux, windows + checksums.txt"]
    Dep["Dependabot (weekly)"] -->|"auto PR for gomod & actions"| CI
```

## 1. Cross-OS CI in `.github/workflows/ci.yml`

GitHub provides standard `ubuntu-latest` and `macos-latest` virtual machines, so I did not need a custom Docker image. I tested on both operating systems because Stenopad watches files with `fsnotify`, which uses `inotify` on Linux and `kqueue` on macOS.

Here are the key parts of `.github/workflows/ci.yml`:

```yaml
jobs:
  test:
    strategy:
      fail-fast: false
      matrix:
        os: [ubuntu-latest, macos-latest]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-go@v7
        with:
          go-version-file: go.mod
      - uses: actions/setup-node@v7
        with:
          node-version: "22"
      - name: Check formatting
        run: |
          unformatted=$(gofmt -l .)
          if [ -n "$unformatted" ]; then exit 1; fi
      - name: Go vet
        run: go vet ./...
      - name: Go vulnerability check
        if: matrix.os == 'ubuntu-latest'
        run: go run golang.org/x/vuln/cmd/govulncheck@latest ./...
      - name: Go tests (with race detector)
        run: go test -race ./...
      - name: Frontend Markdown unit tests
        run: node --test internal/web/markdown_test.mjs
      - name: Build single binary
        run: go build -o ./steno ./cmd/steno
```

Five small details make this workflow practical:

- **`fail-fast: false`:** If one OS fails, GitHub still finishes the other OS so you see whether the failure is OS-specific.
- **`go-version-file: go.mod`:** CI reads the exact Go version from `go.mod` instead of hardcoding a version that drifts over time.
- **`actions/setup-node` for CI tests only:** Stenopad needs zero Node.js at build time or runtime. CI installs Node 22 only to run `node --test internal/web/markdown_test.mjs`, which tests our vanilla JavaScript Markdown renderer.
- **`if: matrix.os == 'ubuntu-latest'` on `govulncheck`:** On GitHub's free plan, public repositories get unlimited minutes, and private repositories get 2,000 minutes per month. However, `macos-latest` consumes minutes at 10x the rate of `ubuntu-latest`, so running OS-independent vulnerability checks on Ubuntu saves quota.
- **`go test -race ./...`:** Enables Go's race detector across file writes, watcher goroutines, and SSE broadcasts.

![GitHub Actions CI workflow showing passing runs on main commits and Dependabot pull requests](/images/github-actions-ci-dependabot.png)

## 2. Cross-Compiling Binaries with GoReleaser

New users should not need Go installed to run a CLI tool. Because Stenopad uses pure Go (`CGO_ENABLED=0`), one `ubuntu-latest` runner cross-compiles binaries for macOS (`arm64` and `amd64`), Linux (`amd64` and `arm64`), and Windows (`amd64`).

### `.goreleaser.yaml`

```yaml
version: 2
builds:
  - id: steno
    main: ./cmd/steno
    binary: steno
    env:
      - CGO_ENABLED=0
    goos: [darwin, linux, windows]
    goarch: [amd64, arm64]
    ignore:
      - goos: windows
        goarch: arm64
    ldflags:
      - -s -w -X github.com/tohweizhong/stenopad/internal/version.Version={{.Version}}
archives:
  - formats: [tar.gz]
    format_overrides:
      - goos: windows
        formats: [zip]
    files: [README.md, LICENSE, skills/stenopad/SKILL.md]
checksum:
  name_template: "checksums.txt"
```

- **`CGO_ENABLED=0`:** Disables C bindings so Go compiles static binaries for every target OS directly from Linux.
- **`ldflags`:** Strips debug tables (`-s -w`) for smaller binaries and injects the Git tag into `internal/version.Version` so `steno --version` prints `0.1.0`.
- **`archives.files` and `checksum`:** Bundles `README.md`, `LICENSE`, and `SKILL.md` into each archive and writes SHA-256 hashes to `checksums.txt`.

### `.github/workflows/release.yml`

```yaml
on:
  push:
    tags:
      - "v*"

permissions:
  contents: write

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0
      - uses: actions/setup-go@v7
        with:
          go-version-file: go.mod
      - uses: goreleaser/goreleaser-action@v7
        with:
          distribution: goreleaser
          version: "~> v2"
          args: release --clean
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

- **`on.push.tags: ["v*"]`:** Runs only when you push a version tag like `git tag v0.1.0 && git push origin v0.1.0`.
- **`permissions: contents: write`:** Grants the built-in `GITHUB_TOKEN` permission to create the GitHub Release and upload archives.
- **`fetch-depth: 0`:** Downloads full commit history instead of a shallow clone so GoReleaser builds accurate release notes.

Cutting `v0.1.0` on a private repository does not make the repository public. Testing `v0.1.0` privately checked that both CI and GoReleaser worked before flipping visibility.

## 3. Lightweight Dependency Security: `govulncheck` and Dependabot

Heavy SAST tools like Semgrep can create noisy findings on a small two-dependency Go CLI. I used two focused, zero-cost tools instead.

### How `govulncheck` works

The Go team maintains `govulncheck`, which queries the Go Vulnerability Database (`vuln.go.dev`). Many dependency scanners flag every CVE in every transitive package inside `go.sum`, even when your program never executes the vulnerable code path. By contrast, `govulncheck` builds a call graph from your packages and reports a vulnerability only when your code actually calls the affected function. That precision keeps CI signal high.

### How Dependabot works

I added `.github/dependabot.yml` to track both Go dependencies and GitHub Actions versions:

```yaml
version: 2
updates:
  - package-ecosystem: "gomod"
    directory: "/"
    schedule:
      interval: "weekly"
  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "weekly"
```

GitHub's dependency tools work together as five pieces:

- **Dependency graph:** GitHub parses manifest files (`go.mod`, `go.sum`, and workflow YAML files) to list every package and version your repository uses. Dependabot relies on this list.
- **Dependabot alerts:** Reads the Dependency graph and alerts you when a dependency has a known CVE.
- **Dependabot security updates:** Opens a pull request immediately when a security patch exists for an alert.
- **Grouped security updates:** Combines multiple security patches for the same package manager into one pull request instead of opening one pull request per CVE.
- **Dependabot version updates:** Runs on the weekly schedule in `dependabot.yml` and opens pull requests for routine updates to Go modules and workflow actions (`actions/checkout`, `actions/setup-go`).

### How `uses:` actions work (and what Dependabot caught)

Each `uses: <owner>/<repo>@<tag>` line in a workflow is not built-in GitHub syntax. It points directly to a public GitHub repository and a release tag for that helper plugin. Stenopad's workflows call four action repositories:

- [actions/checkout](https://github.com/actions/checkout) — clones your repository onto the runner.
- [actions/setup-go](https://github.com/actions/setup-go) — installs the Go toolchain matching `go.mod`.
- [actions/setup-node](https://github.com/actions/setup-node) — installs Node 22 for the frontend Markdown unit tests.
- [goreleaser/goreleaser-action](https://github.com/goreleaser/goreleaser-action) — installs and runs GoReleaser during tagged releases.

When my coding agent first drafted `ci.yml` and `release.yml`, it wrote `@v4`, `@v5`, and `@v6` from older training defaults. Every Dependabot pull request triggers `ci.yml` automatically. Within a minute of pushing `dependabot.yml`, Dependabot noticed newer releases on those four repositories and opened four pull requests to update every tag to `@v7`. Both `ubuntu-latest` and `macos-latest` checks (`2/2`) passed on every pull request, so I merged all four into `main`.

![Four automated Dependabot pull requests with passing 2/2 CI checks on GitHub](/images/github-dependabot-prs.png)

Opening one of those pull requests shows a one-line diff updating `actions/setup-go` across both `ci.yml` and `release.yml`.

![Dependabot pull request diff updating actions/setup-go from v5 to v7 in ci.yml and release.yml](/images/github-dependabot-diff.png)

In the GitHub repository UI, these settings now sit under **Settings → Security and quality → Advanced Security** (rather than *Code security*). Enable **Dependency graph**, **Dependabot alerts**, **Dependabot security updates**, and **Grouped security updates**. GitHub provides all four features for free on both private and public repositories.

![GitHub Advanced Security settings showing Dependency graph and Dependabot toggles](/images/github-advanced-security.png)

## 4. The Git Commit Email Privacy Surprise

Before making any repository public, I checked how my email appeared on GitHub. Appending `.patch` to a GitHub commit URL (`https://github.com/<user>/<repo>/commit/<sha>.patch`) exposed my personal Gmail on line 2:

```text
From: tohweizhong <personal-email@example.com>
```

That happened even though **Keep my email addresses private** was active in GitHub Email Settings.

![GitHub Email Settings showing Keep my email addresses private enabled and Block command line pushes disabled](/images/github-email-privacy.png)

That first toggle applies only to web-based edits on github.com. Local `git commit` commands still stamp `git config user.email` directly into each commit object before pushing.

I fixed this in four steps:

1. Enabled **Block command line pushes that expose my email** in GitHub Email Settings.
2. Configured my local Git email to GitHub's noreply address:
   ```bash
   git config --global user.email "<username>@users.noreply.github.com"
   ```
3. Rewrote the eight existing commits in the private repository with `git filter-branch` so both author and committer emails matched the noreply address.
4. Ran `git push --force origin main` once and checked the `.patch` URL again.

## Key Takeaways

- Test `fsnotify` code on both `ubuntu-latest` and `macos-latest`, while scoping OS-independent checks like `govulncheck` to Ubuntu.
- Use `CGO_ENABLED=0` and GoReleaser on `ubuntu-latest` to ship macOS, Linux, and Windows binaries without paying for macOS release runners.
- Check `.patch` URLs and configure your GitHub noreply email locally before flipping a repository from private to public.
