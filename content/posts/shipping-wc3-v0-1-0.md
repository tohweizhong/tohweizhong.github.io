---
title: "Shipping wc3 v0.1.0: Open-Sourcing a Warcraft III Replay CLI in Go"
date: 2026-12-31T22:46:31+08:00
location: "Singapore"
tags: ["go", "cli", "github-actions", "devops"]
summary: "How I turned wc3 into a public Go CLI with auto-detection, match history, benchmarks, APM, stats, and automated v0.1.0 releases."
draft: false
---

In my [first post on `wc3`](/posts/building-a-zero-dependency-warcraft-3-replay-cli-in-go/), I built a personal Go parser for Warcraft III: Reforged 2.0 `.w3g` replays. That early version only ran `latest`, `build`, and `watch`, and it needed a manual `WC3_REPLAY_DIR` environment variable.

Today I released [**`wc3 v0.1.0`**](https://github.com/tohweizhong/wc3-cli/releases/tag/v0.1.0) as a public repository at [`tohweizhong/wc3-cli`](https://github.com/tohweizhong/wc3-cli). Preparing a personal tool for other players forced clearer scope boundaries, cross-platform ergonomics, real bug fixes, and automated release packaging.

## Keeping Scope Focused on Offline Analysis

My first prototype leaned toward my own 4v4 Orc games. Before making the repository public, I reshaped every command, test, and document for all four races and all match formats (`1v1`, `2v2`, `3v3`, `4v4`, and FFA).

I also drew a strict network boundary. [W3Champions](https://www.w3champions.com/) is the main community ladder for Warcraft III and exposes public match APIs. I kept W3Champions API calls out of `wc3` for three reasons:

- **Offline reliability:** `wc3` reads local `.w3g` files only, with zero network calls and zero third-party API breakage.
- **No accidental rate-limiting:** An open-source CLI should not send automated download bursts to a community server.
- **Native replay support:** W3Champions matches save standard Reforged `.w3g` files, so downloaded W3Champions replays work immediately with `wc3`.

```mermaid
flowchart TB
    subgraph Inputs["1. Read-Only Inputs (Zero Game Folder Writes)"]
        Discover["OS Replay Discovery (macOS / Windows + OneDrive / Linux + Proton)"]
        LocalReplays["Local .w3g Replays (LastReplay.w3g + Autosaved)"]
        RefReplays["Reference Replay Folders (benchmarks/replays)"]
        Discover --> LocalReplays
    end

    subgraph Engine["2. Binary Engine and Concurrency (cmd/wc3/w3g.go + codes.go)"]
        Pool["Bounded Goroutine Worker Pool (sync.WaitGroup)"]
        Decomp["68-Byte Header + Zlib Decompressor (12B Reforged / 8B Classic)"]
        Walker["Timeslot Walker (0x7A Prefix, 0x16/0x19 APM, 0x20 Chat, 0x17 Outcomes)"]
        Lookup["Object Lookup Table (4 Races + Tavern Heroes)"]
        Pool --> Decomp
        Decomp --> Walker
        Lookup --> Walker
    end

    subgraph Storage["3. Local Persistence and Baselines (history.go + benchmark.go)"]
        History["history.jsonl + SHA-256 Dedup"]
        Archive["Optional Replay Archive (replays/*.w3g)"]
        BenchJSON["Baseline JSON (P25 / Median / P75)"]
        History --> Archive
    end

    subgraph CLI["4. CLI Surfaces and Outputs (main.go + compare.go + stats.go)"]
        Single["Single Match (latest --chat / build / watch)"]
        Compare["Comparison (compare: Same / Cross / Baseline)"]
        Stats["Trends (stats: Hero / Race / Map)"]
        Out["Outputs (tabwriter / --json for AI Agents / --md / --csv)"]
        Single --> Out
        Compare --> Out
        Stats --> Out
    end

    LocalReplays -->|"single replay"| Decomp
    LocalReplays -->|"folder sync / stats"| Pool
    RefReplays -->|"folder benchmark / stats"| Pool
    Walker --> Single
    Walker --> History
    Walker --> BenchJSON
    Walker --> Compare
    History --> Stats
    History --> BenchJSON
    BenchJSON --> Compare
```

## Zero-Config Ergonomics and Local Match History

Dogfooding `wc3` exposed one immediate friction point. Running `wc3 latest` failed whenever `WC3_REPLAY_DIR` did not exist in the shell environment.

I added automatic replay folder discovery across macOS, Windows (including OneDrive-redirected `Documents` folders), and Linux (native, Wine, Lutris, and Steam Proton prefixes). When multiple Battle.net account folders exist on one machine, `wc3` selects the folder that holds the newest `.w3g` file. Adding a `WC3_PLAYER` environment variable also removes repeated `--player` flags across `build`, `compare`, `watch`, `history`, and `stats`.

Warcraft III overwrites `LastReplay.w3g` after every game. To preserve match data without changing game folders, I added an append-only local log at `~/.local/share/wc3/history.jsonl` (or `%LOCALAPPDATA%\wc3\history.jsonl` on Windows). Inspection commands write nothing to disk, and `wc3` creates the log only when a history command runs:

- **`wc3 watch`** polls the replay folder read-only and appends finished games to `history.jsonl`. Passing `--archive` copies each replay into `~/.local/share/wc3/replays/`.
- **`wc3 history sync`** scans `Replays/` and `Autosaved/Multiplayer/` recursively and imports unrecorded replays.
- **Deduplication:** Every record stores a [`crypto/sha256`](https://pkg.go.dev/crypto/sha256) hash of the raw `.w3g` bytes (`crypto/sha256` computes cryptographic hashes in the Go standard library). Importing both `LastReplay.w3g` and an identical autosaved replay creates one entry.

Each JSONL entry records match metadata and per-player summaries (~1.5 KB per match) rather than raw action streams. That compact shape keeps scans fast today and maps directly to SQLite tables if hundreds of matches later need SQL queries.

## Benchmarks, Comparisons, APM, Chat, and Stats

With local history in place, I added four analysis commands from the roadmap:

- **`wc3 benchmark`** scans any folder of `.w3g` replays concurrently with a bounded goroutine pool using [`sync.WaitGroup`](https://pkg.go.dev/sync#WaitGroup), which waits for a group of goroutines to finish. Users filter by `--format`, `--race`, `--hero`, or `--unit` (for example, `--unit "Headhunter,Berserker"`) to produce a shareable P25, median, and P75 JSON baseline.
- **`wc3 compare`** compares two players in the same replay, across two different replays, or against a saved `--baseline` JSON file using [`text/tabwriter`](https://pkg.go.dev/text/tabwriter) for aligned terminal columns.
- **`wc3 stats`** aggregates winrates, APM, and average timings grouped by first hero, race, and map from `history.jsonl` or a replay folder. It prints terminal tables, `--json`, Markdown (`--md`), or CSV rows. CSV export uses [`encoding/csv`](https://pkg.go.dev/encoding/csv) to format comma-separated values.
- **APM and `--chat`** compute overall and early-game (0–5m) actions per minute across every command, and `wc3 latest --chat` decodes `0x20` chat blocks.

Newcomers can test `wc3` without installing Warcraft III. The `benchmarks/` folder includes four high-MMR 1v1 replays across all four races and six 4v4 replays.

```text
$ wc3 compare benchmarks/replays/1v1/w3c_1v1_2228_OrcvUD_6b36508529a47ff1bf58962f.w3g --a Andyyc --b AngryAcolyte
Compare: Andyyc#3211 (Orc, w3c_1v1_2228_OrcvUD_6b36508529a47ff1bf58962f.w3g) vs. AngryAcolyte#1835 (Undead, w3c_1v1_2228_OrcvUD_6b36508529a47ff1bf58962f.w3g)
METRIC                Andyyc#3211               AngryAcolyte#1835     DELTA (A-B)
Altar                 00:05                     00:08                 -2s
First Production      00:32                     00:03                 +28s
Hero 1                Far Seer (01:06)          Death Knight (01:13)  -6s
Hero 2                Shadow Hunter (05:05)     Lich (05:21)          -15s
Hero 3                Tauren Chieftain (08:11)  Dark Ranger (08:40)   -29s
Tier 2                02:43                     02:57                 -14s
Tier 3                05:36                     05:43                 -7s
Workers @ 5:00        6                         3                     +3
Combat Units @ 5:00   7                         10                    -3
Upgrades              7                         2                     +5
APM                   231                       275                   -44
APM (0-5m)            257                       253                   +4
```

## Real Bugs and Surprises Before Release

Testing against real Battle.net and W3Champions replays surfaced four concrete bugs and protocol details.

### 1. Confirmed team outcomes in 1v1 replays

Running `wc3 stats --dir benchmarks/replays/1v1` on four 1v1 games printed `4W - 0L - 4?`. Every winner had a confirmed win, while every loser appeared as `unknown`.

In Warcraft III replays, only the surviving winner receives the `0x09` victory leave code. Losers often exit first with `0x07`. Adding a team-level rule in `cmd/wc3/w3g.go` fixed the bug and turned the 1v1 summary into `4W - 4L - 0? (8 confirmed)`:

```go
// If any active player received WC3's confirmed victory code (0x09), we know the winning team.
for _, p := range rep.Players {
	if p.Observer {
		continue
	}
	if p.LeaveResult == 0x09 {
		if p.Team == target.Team {
			return "won"
		}
		return "lost"
	}
}
```

### 2. Warcraft III APM counting rules

Naive action counting inflates APM by 30% to 50%. Three `.w3g` protocol rules matter for accurate numbers:

- **Paired selection clicks:** Switching unit selection writes a `0x16` deselect (`mode=0x02`) and a `0x16` select (`mode=0x01`) inside one command block. `wc3` counts that pair as one action while still counting standalone Shift-deselects.
- **Auto-generated subactions:** Warcraft III writes `0x1A` and `0x19` subgroup syncs after every selection or hotkey press, and Reforged 2.0 prepends `0x7A` command headers. `wc3` excludes all three from APM.
- **Active play time:** Dividing by full match length penalizes early leavers in team games. `wc3` divides by each player's active duration (`LeftAtMS` when earlier than `DurationMS`).

Testing the parser on the four high-MMR 1v1 replays produced a median of `231 APM`, matching expected tournament ranges.

### 3. W3Champions strips `0x20` chat blocks

Testing `wc3 latest --chat` on all ten W3Champions replays printed `Chat: (none)`. Inspecting the raw decompressed stream explained why: W3Champions removes `0x20` player chat blocks from public downloads for privacy, leaving only `0x60` trigger commands like `-gg`. Running the same binary on a live Battle.net replay decoded allied chat immediately.

### 4. Variable shadowing and test-helper time ordering

Two quick Go catches appeared during tests:

- **Package shadowing:** Naming a local `flag.FlagSet` variable `fs` inside `runHistorySync` shadowed the `"io/fs"` import, failing compilation on `fs.DirEntry`.
- **Synthetic test ordering:** My synthetic `.w3g` test builder emitted all `LeaveGame` blocks at the end of the file, stamping early leavers at full match duration. Interleaving leave events chronologically by `leftAtMS` fixed the APM early-leaver test.

## Go Packaging, CI, and Automated Releases (`v0.1.0`)

Before tagging `v0.1.0`, I made three standard Go packaging choices:

- **Moved Go sources to `cmd/wc3/`:** Go names `go install` binaries after the last path segment. Keeping `package main` at the repository root would install `wc3-cli` instead of `wc3`. Moving sources into `cmd/wc3/` makes `go install github.com/tohweizhong/wc3-cli/cmd/wc3@v0.1.0` install `wc3`.
- **Lowered `go.mod` to `go 1.22`:** Local `go mod init` stamped `go 1.27.5` into `go.mod`, even though `wc3` uses only Go 1.22 standard library APIs. Lowering the floor lets users on Go 1.22 or newer build and install without upgrading Go.
- **Pre-public grep audit:** Scanning tracked files caught a personal Battle.net folder ID inside `cmd/wc3/main_test.go`, which I replaced with `123456789` before making the repository public.

For CI, `.github/workflows/ci.yml` uses [`actions/checkout`](https://github.com/actions/checkout) (clones the repository) and [`actions/setup-go`](https://github.com/actions/setup-go) (installs Go on the runner) across `ubuntu-latest`, `macos-latest`, and `windows-latest`. Each job runs `go vet ./...`, `go test` (with `-race` on Linux and macOS), `go build`, and real-replay smoke commands on `benchmarks/replays/1v1`.

Unlike my earlier [GoReleaser workflow](/posts/github-actions-ci-goreleaser-go-cli/), `.github/workflows/release.yml` uses pure Go cross-compilation (`CGO_ENABLED=0`) and [`gh`](https://cli.github.com/) (GitHub's official CLI) with zero third-party release actions:

```yaml
- name: Build cross-platform release archives
  env:
    TAG: ${{ github.ref_name }}
    CGO_ENABLED: "0"
  run: |
    mkdir -p dist
    for target in "darwin arm64" "darwin amd64" "linux amd64" "linux arm64" "windows amd64"; do
      set -- $target
      GOOS="$1"
      GOARCH="$2"
      BIN="wc3"
      [ "$GOOS" = "windows" ] && BIN="wc3.exe"
      STAGE="dist/wc3_${TAG}_${GOOS}_${GOARCH}"
      mkdir -p "$STAGE"
      GOOS="$GOOS" GOARCH="$GOARCH" go build \
        -trimpath \
        -ldflags "-s -w -X main.version=${TAG}" \
        -o "${STAGE}/${BIN}" ./cmd/wc3
      cp README.md LICENSE "$STAGE/"
    done
```

Each stripped binary (`-s -w`) compiles to `~1.3 MB` to `~1.5 MB`. Pushing tag `v0.1.0` passed all tests, built all five archives with SHA-256 `checksums.txt`, and published the GitHub Release on the first run.

## Learnings and Next Steps

Testing against real third-party replays caught far more edge cases than synthetic tests alone. Confirmed team outcomes, APM deselect deduplication, and `cmd/wc3/` install naming all came from running the tool as a regular player rather than its author.

Next milestones for `v0.2.0` include:

- **Idle worker and production gap metrics:** Flag early Town Hall and Barracks downtime without false positives across all four races.
- **Ubuntu 26.04 Proton/Lutris verification:** Test auto-detection end-to-end on a Linux Warcraft III installation.
- **GitHub Actions runtime upgrade:** Update workflow actions ahead of GitHub's Node 20 runner deprecation.
