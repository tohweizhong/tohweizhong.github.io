---
title: "Building a Zero-Dependency Warcraft III Replay CLI in Go"
date: 2026-12-30T00:16:00+08:00
location: "Singapore"
tags: ["go", "cli", "antigravity"]
summary: "How I learned Go by building wc3, a read-only Warcraft III Reforged 2.0 replay CLI wired into Google Antigravity."
draft: false
---

I built [**`wc3`**](https://github.com/tohweizhong/wc3-cli) as a personal Go learning project with one practical goal. After a 4v4 Warcraft III match ends, I want an AI agent to read my `.w3g` replay and grade my opening build order. Instead of scrubbing through the game client, `wc3` extracts structured JSON that [Google Antigravity](https://antigravity.google/) (`agy`) and Pi (`pi`) read directly.

Three rules guided the build from the first line:

- **Strictly read-only:** `wc3` opens replay files only for reading and never changes game folders.
- **No hardcoded paths:** The tool accepts `--dir` or `WC3_REPLAY_DIR` so the same binary runs on macOS today and Ubuntu 26.04 under Proton later.
- **Zero external dependencies:** `go.mod` contains zero third-party packages.

## Learning Go First, Delegating Second

To learn Go rather than watch an agent generate code, I ran the first half of the session in coach-only mode. I stepped back to a minimal `hello <name>` command first to grasp `os.Args` and `os.Exit`, then hand-coded directory scanning, flag parsing, JSON output, and the 68-byte `.w3g` header reader.

Two Go behaviors stood out while writing those files by hand:

- **Simpler multi-file packages than Python:** Moving replay structs into `w3g.go` inside `package main` made every type and function visible to `main.go` with no relative imports or module-path confusion.
- **Imports only for explicit names:** Calling methods like `entry.Name()` or `info.ModTime().After(...)` works without importing `io/fs` or `time` unless my code names that package directly.

Once Go's core idioms clicked and `xxd` exposed the 12-byte Reforged block header, I handed the remaining implementation to the agent. It wrote the zlib block decompression, object lookup tables, subcommands, and synthetic unit tests.

## Why Go Fits CLI Backends (and 100% Standard Library)

Wiring [`flag.NewFlagSet`](https://pkg.go.dev/flag#NewFlagSet) with `flag.ErrHelp` and pointer flags (`*dir`, `*jsonOut`) was the moment Go's CLI design clicked for me. Go dominates developer CLIs (`gh`, `docker`, `kubectl`, `terraform`, `fzf`) because it acts as a reliable local backend for both humans and AI agents. When an agent invokes `~/.local/bin/wc3` from a non-interactive subshell, runtime setup bugs matter more than peak throughput.

Comparing Go against the other common CLI stacks made the choice clear:

- **Versus Python and Node.js:** Interpreted tools depend on host runtimes, `venv` paths, or `node_modules` trees, and pay cold-start latency on every call. Go compiles into one standalone native binary that starts in milliseconds with zero runtime dependencies, as in my earlier [Go CLI release workflow](/posts/github-actions-ci-goreleaser-go-cli/).
- **Versus Rust:** Rust also compiles into fast single binaries with no runtime dependencies. For a learning project, Go trades low-level memory control for faster compile times, a smaller language surface, and a broader standard library.
- **Built-in cross-compilation:** Go compiles native binaries for another OS from one command (`GOOS=linux GOARCH=amd64 go build`), which simplifies moving `wc3` from macOS to Ubuntu 26.04 later.

I skipped [`cobra`](https://github.com/spf13/cobra) and used `flag.NewFlagSet`, which parses command-line flags without global state. Keeping `main()` small and passing `args`, `stdout`, and `stderr` into a `run()` function lets unit tests pass in-memory buffers (`bytes.Buffer`) directly.

```mermaid
flowchart LR
    File[".w3g Replay File"] --> Header["68-Byte Header (encoding/binary)"]
    Header --> Blocks["Zlib Blocks (12B Reforged / 8B Classic)"]
    Blocks --> Stream["Decompressed Stream + 0x7A Action Walker"]
    Stream --> CLI["wc3 latest / build / watch"]
    CLI -->|"--json"| Agent["Antigravity (agy) / Pi Coaching"]
```

I also evaluated existing Go `.w3g` parser libraries before writing the action parser:

- [`nielsAD/gowarcraft3`](https://github.com/nielsAD/gowarcraft3) provides Go packages for Warcraft III network protocols and replay files, but its protocol docs target versions up to patch 1.32.
- [`efskap/warcrumb`](https://github.com/efskap/warcrumb) parses Warcraft III metadata and events in Go, but Reforged 2.0 introduced newer command framing.

My test replay came from Warcraft III: Reforged 2.0 (`version 10200`, `build 7003`). Writing a focused parser in standard Go gave full control over modern patches with zero dependency drift.

## Decoding Warcraft III: Reforged 2.0 Replays

Every `.w3g` file starts with a 68-byte little-endian header. Go's [`encoding/binary`](https://pkg.go.dev/encoding/binary) package reads raw bytes directly into a struct when every field uses an exact fixed width:

```go
type w3gHeader struct {
	Magic            [28]byte
	HeaderSize       uint32
	CompressedSize   uint32
	HeaderVersion    uint32
	DecompressedSize uint32
	BlockCount       uint32
	GameID           [4]byte
	Version          uint32
	Build            uint16
	Flags            uint16
	DurationMS       uint32
	CRC32            uint32
}
```

`binary.Read(f, binary.LittleEndian, &hdr)` populates all twelve fields in one call. Just like [`encoding/json`](https://pkg.go.dev/encoding/json), `encoding/binary` reads only exported (capitalized) struct fields.

Right after byte 68, the file stores `BlockCount` compressed blocks. Classic Warcraft III used an 8-byte block header, while Reforged 1.32 and 2.0 expanded it to 12 bytes. I used `xxd` (a standard hex-dump CLI) to inspect the 32 bytes starting at offset 68 (`0x44`) of a real Patch 2.0 replay:

```text
00000044: 760e 0000 0020 0000 88dd e90c 7801 9c59
```

Reading those bytes in little-endian order reveals the exact Reforged 2.0 block layout:

- `76 0e 00 00` = `3,702` bytes (`CompressedSize`, `uint32`)
- `00 20 00 00` = `8,192` bytes (`DecompressedSize`, `uint32`)
- `88 dd e9 0c` = 4-byte block checksum (`uint32`)
- `78 01` at offset `0x50` (`68 + 12`) = start of the zlib stream

Decompressing each block with [`compress/zlib`](https://pkg.go.dev/compress/zlib) required one key detail. Warcraft III flushes replay blocks with `Z_SYNC_FLUSH` rather than a full zlib stream footer. Calling `io.ReadAll` on the zlib reader triggers `io.ErrUnexpectedEOF`, whereas calling `io.ReadFull` into a buffer sized to `DecompressedSize` reads all 90 blocks (`733,729` bytes) with zero errors.

## Real Bugs and Surprises From the Session

Building `wc3` step by step surfaced five real catches worth recording.

### 1. Early Go syntax and tooling lessons

Hand-coding the first three steps exposed four Go idioms right away:

- **Errors are plain values:** Calling `fmt.Errorf(...)` without `return` discards the error and lets execution continue into a panic.
- **Brace placement matters:** Placing `else` on a new line after `}` fails to compile because Go inserts automatic semicolons at line ends.
- **[`go vet`](https://pkg.go.dev/cmd/vet) catches silent tag typos:** `go vet` is Go's built-in static analyzer. It caught a missing closing quote in `` `json:"player,omitempty` `` that still compiled while silently breaking JSON output.
- **Trailing newlines in zsh:** Omitting `\n` in `fmt.Printf` caused zsh to print a highlighted `%` marker at the end of stdout.

### 2. Cracking Reforged 2.0's `0x7A` action prefix

After decompressing all 90 blocks, the player list, map path, and 4v4 slots decoded cleanly. Walking sub-actions inside `0x1F` timeslots initially missed unit-training commands (`0x10`) and reported hundreds of unknown opcodes.

Reforged 2.0 prepends a new `0x7A` opcode before standard unit commands. My first guess skipped 20 payload bytes after `0x7A`, which misaligned the cursor by 4 bytes. Counting the total byte length of every `0x7A` command block solved the offset:

- `17` bytes = `1 + 16` (`0x7A` alone)
- `32` bytes = `17 + 15` (`0x7A` followed by a 15-byte `0x10` train/upgrade command)
- `34` bytes = `17 + 17` (two consecutive `0x7A` records)

Changing the skip from 20 bytes to 16 bytes dropped unknown opcodes across the entire 14-minute 4v4 replay to **zero**. Every Peon, Altar, Burrow, War Mill, Barracks, Hero, and Stronghold action appeared with millisecond precision.

### 3. Positional arguments before flags in `flag.NewFlagSet`

Go's standard `flag.NewFlagSet` stops parsing flags at the first non-flag argument. A command like `wc3 build LastReplay.w3g --player OrcPlayer --until 5m --json` would ignore every flag after the filename. Adding a small `reorderFlags()` helper moves flags ahead of positional arguments so both argument orders work.

### 4. `uint16` overflow in synthetic unit tests

To run [`go test`](https://pkg.go.dev/cmd/go#hdr-Test_packages) offline without committing personal `.w3g` replays, I wrote an in-memory `.w3g` generator in `w3g_test.go`. Its first run failed because jumping from `03:00` to `05:20` (`140,000` ms) overflowed the `uint16` timeslot delta (`65,535` ms maximum). Splitting large time jumps into intermediate empty timeslots fixed the test generator.

### 5. `.w3g` replays have no explicit winner field

Warcraft III replays do not store a `winner` field in the header. They record only `0x17` LeaveGame events as players exit. In 4v4 Battle.net games, players often quit before the final building falls, stopping the recording when the local player leaves. `wc3` therefore reports `won` or `lost` only when explicit leave codes exist, and labels heuristic results as `likely_won`, `likely_lost`, or `unknown` so agents never invent a match result.

## Inspecting Build Orders and Wiring Into Antigravity

Because Warcraft III uses a deterministic lockstep engine, a `.w3g` file logs every player in the lobby. That lets `wc3 build` extract either my own opening or an opponent's build order from the same replay:

```json
{
  "name": "LastReplay.w3g",
  "map": "(8)TwilightRuins_LV.w3x",
  "format": "4v4",
  "version": 10200,
  "build": 7003,
  "until": "5m0s",
  "player": {
    "name": "OrcPlayer#1234",
    "race": "Orc",
    "team": 0,
    "outcome": "likely_lost"
  },
  "milestones": {
    "first_hero": "Far Seer",
    "first_hero_at": "01:26",
    "tier2_at": "03:00",
    "unit_counts": {
      "Peon": 9,
      "Troll Headhunter": 6
    }
  }
}
```

### Dogfooding `/wc3` on a Real 4v4 Replay

Running the new `/wc3` skill on a 14-minute match compared my Orc opening side-by-side against an opponent Orc in the same lobby:

| Milestone | My Orc (Far Seer) | Opponent Orc (Blademaster) |
| :--- | :--- | :--- |
| Altar of Storms | `00:22` | `00:08` |
| First Hero | `01:26` (Far Seer) | `01:10` (Blademaster) |
| Voodoo Lounge (Shop) | `05:51` | `01:43` |
| Stronghold (Tier 2) | `03:00` | `03:33` |
| Fortress / Berserker Upgrade | `06:53` / `09:19` | — |

Three concrete takeaways came straight from those timestamps:

- **Faster tech curve:** My Stronghold (`03:00`) beat the opponent Orc by 33 seconds, with zero cancelled units across the match.
- **Late Altar and first hero:** Starting the Altar at `00:22` instead of `00:08` delayed my first hero by 16 seconds.
- **Delayed Voodoo Lounge and early towers:** Two early Watch Towers (`02:20` and `04:38`) delayed my Voodoo Lounge to `05:51` and my first Healing Salve to `08:53`. The opponent Orc built a shop at `01:43` and an expansion Great Hall at `04:33`.

I compiled `wc3` into `~/.local/bin/wc3` and bundled its agent instructions inside the repository at `skills/wc3/SKILL.md`:

```yaml
---
name: wc3
description: >-
  Inspect Warcraft III (.w3g) replays and evaluate 4v4 build orders using the
  read-only `wc3` CLI. Use when reviewing a recent match, checking player build
  timings (e.g. Orc Headhunter/Berserker openings with any hero order), or
  comparing builds against allies or opponents in the same replay.
---
```

Instead of placing a niche Warcraft III skill inside my shared [`agent-skills`](https://github.com/tohweizhong/agent-skills) repository, I registered `~/Documents/coding/wc3-cli/skills` in `~/.gemini/config/skills.json`:

```json
{
  "entries": [
    {
      "path": "~/Documents/coding/dev-bootstrap/skills"
    },
    {
      "path": "~/Documents/coding/agent-skills/skills"
    },
    {
      "path": "~/Documents/coding/wc3-cli/skills"
    }
  ]
}
```

Running [`inspect-agy-setup`](https://github.com/tohweizhong/agent-skills/tree/main/skills/inspect-agy-setup) (covered in my [Antigravity context audit post](/posts/auditing-always-on-context-and-prompt-caching-in-antigravity/)) confirmed that the `wc3` skill adds `~89` always-on stub tokens, keeping total always-on skill stubs at `~666 / 20,000` tokens.

## Learnings and Next Steps

Writing a binary parser in standard Go taught me slices, pointers, `error` values, `io.Writer`, `defer`, `encoding/binary`, `compress/zlib`, and table-driven tests faster than toy exercises. Keeping `wc3` read-only and zero-dependency also makes it straightforward to port to Ubuntu 26.04 later.

Next milestones in `ROADMAP.md` include:

- **`wc3 compare`:** Side-by-side build comparison between two players in the same replay using [`text/tabwriter`](https://pkg.go.dev/text/tabwriter).
- **APM and `--chat`:** Calculating actions per minute and decoding `0x20` chat blocks.
- **Autosaved replay history and `wc3 stats`:** Scan Warcraft III's `Autosaved/Multiplayer` folder in parallel with Go goroutines and append summaries to `~/.local/share/wc3/history.jsonl`. Graduate to SQLite ([`database/sql`](https://pkg.go.dev/database/sql)) only if hundreds of replays require SQL queries.
