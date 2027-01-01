---
title: "Managing Agent Skills Across Local, Remote, and Multi-Harness Runtimes"
date: 2027-01-01T16:04:00+08:00
location: "Singapore"
tags: ["antigravity", "cli", "devops", "pi", "opencode"]
summary: "How I split agent skills into three ownership buckets and turned agent-skills into a portable hub for local, remote, and multi-harness runtimes."
draft: false
---

In my [earlier context audit post](/posts/auditing-always-on-context-and-prompt-caching-in-antigravity/), I wired local skills into [Google Antigravity](https://antigravity.google/) through `~/.gemini/config/skills.json`. That file lists external folders that Antigravity scans for `SKILL.md` instruction packages. It kept every skill inside version control on one laptop.

That layout broke as soon as I started using Antigravity Remote Agents. Remote Agents run agent sessions inside isolated cloud Linux containers instead of on a local computer. Those containers cannot read local `~/.gemini/config/skills.json` paths or sibling project folders on my Mac.

To solve this gap across Antigravity, [`pi`](https://github.com/badlogic/pi-mono) (an open-source terminal coding harness), and [`opencode`](https://opencode.ai/) (a terminal coding agent), I rebuilt [**`tohweizhong/agent-skills`**](https://github.com/tohweizhong/agent-skills) as a single portable skill hub.

## Why My First Skill Layout Broke on Remote Agents

My original setup scattered skills across four places on disk:

- **Global skills folder (`~/.gemini/config/skills/`):** Held a manual clone of [`danyuchn/asd-ste100-skill`](https://github.com/danyuchn/asd-ste100-skill) (a Simplified Technical English writing skill) and a local symlink to `stenopad`.
- **Private workstation repo (`dev-bootstrap`):** Held `blog-editor` alongside macOS bootstrap scripts.
- **Public skills repo (`tohweizhong/agent-skills`):** Held only `inspect-agy-setup`.
- **Tool repos:** Held `wc3` and `stenopad` next to their [Go](https://go.dev/) code.

Two problems appeared when I ran a cloud Remote session on a coding repo. First, the cloud container had no access to any local skill path. Second, my `blog-editor` validator (`blog-check.py`) hardcoded local macOS paths for both this [Hugo](https://gohugo.io/) blog repo and the `ste-lint.py` style linter.

## A Three-Bucket Ownership Model

Putting every skill into one giant repo creates the opposite problem. A cloud Linux container does not need macOS bootstrap scripts, and a standalone skills repo drifts from CLI flags when tools change.

Instead, I split every skill by runtime boundary into three clear buckets:

```mermaid
flowchart TB
    subgraph Portable["1. Portable Hub (tohweizhong/agent-skills)"]
        FirstParty["1st-Party Skills (blog-editor, oss-ship, pair-learn, remote-closeout)"]
        ThirdParty["Pinned 3P Manifest (external-skills.json -> external/)"]
    end

    subgraph CLIRepos["2. CLI-Coupled Tool Repos"]
        StenoWC3["stenopad & wc3-cli (skills/ next to Go code)"]
        Acpbox["agy-acpbox (plugin/skills/ next to Go code)"]
    end

    subgraph Workstation["3. Workstation-Local (private dev-bootstrap)"]
        MacSkills["dev-bootstrap & local closeout (macOS, local CLI state)"]
    end

    Portable ~~~ CLIRepos
    CLIRepos ~~~ Workstation
```

- **Portable hub (`tohweizhong/agent-skills`):** Holds all general skills that work across macOS, Linux, and cloud containers, plus a declarative manifest for third-party skills.
- **CLI-coupled repos:** My [Stenopad](/posts/shipping-stenopad-v0-1-0/), [`tohweizhong/wc3-cli`](https://github.com/tohweizhong/wc3-cli) ([wc3 v0.1.0 post](/posts/shipping-wc3-v0-1-0/)), and [agy-acpbox](/posts/designing-agy-acpbox-steering-sandboxed-acp-agents/) projects keep their skills inside their own repos. Each skill stays version-locked to its CLI flags and JSON output.
- **Workstation-local repo (private `dev-bootstrap`):** Keeps macOS-only bootstrap rules (`dev-bootstrap`) and my local multi-repo `closeout` orchestrator, which reads local scratchpad files and calls the local Antigravity Conversations API.

## Mining 25 Past Sessions to Decide What Skills Earn Their Keep

Before writing new skills, I scanned all 25 prior local transcripts (`580` user messages) to measure real habits instead of guessing. The audit showed three clear facts:

- **Existing skills already covered ~80% of recurring work:** `stenopad` (`12` sessions), `blog-editor` (`6`), `asd-ste100` (`6`), and `wc3` (`5`) carried most daily volume.
- **Most high-use skills are strictly local:** `stenopad`, `wc3`, `dev-bootstrap`, and `inspect-agy-setup` read local files on my Mac and do not belong in a cloud container.
- **Two recurring manual habits lacked portable skills:** Repeated Go open-source releases and hands-on learning sessions both followed strict patterns that I kept explaining by hand.

That transcript audit produced three lean portable skills inside `tohweizhong/agent-skills`:

- **`remote-closeout`:** A portable closeout checklist for cloud and non-Mac runtimes. It runs tests, scans diffs for secrets or personal emails, and prepares a pull request. It also offers a `wz.log` blog seed or draft pull request and prints a local handoff block with a suggested conversation title.
- **`oss-ship`:** Encodes the [GitHub Actions](https://docs.github.com/en/actions) (GitHub's CI/CD automation runner) workflows and pre-public audit I repeated across four Go repos. It checks full `git log` email privacy, fresh-user `README.md` clarity, least-privilege `ci.yml`, and pure-Go `release.yml` packaging behind a confirmation gate.
- **`pair-learn`:** Switches any coding agent into guided tutor mode. The agent never edits target files unless asked and teaches one small step at a time. It reviews code on `check` and switches to autonomous edits only when I say `take over`.

The audit also saved me from over-building. Low-frequency ideas stayed out of `agent-skills` until real repetition earns them a permanent stub.

## Pinning Third-Party Skills Without Submodules

Third-party skills create a familiar dependency problem. Copy-pasting upstream files makes updates manual, while [`git submodule`](https://git-scm.com/docs/git-submodule) (Git's nested-repository pointer) breaks whenever someone forgets `--recurse-submodules`.

To handle `asd-ste100` and future third-party skills without either trap, I added `external-skills.json` at the root of `agent-skills`:

```json
{
  "skills": [
    {
      "name": "asd-ste100",
      "repo": "https://github.com/danyuchn/asd-ste100-skill.git",
      "ref": "d0840dcf1696a499e86b80a1f49af674b53f419c",
      "subpath": "",
      "remote": true,
      "notes": "Simplified Technical English (ASD-STE100) writing rules and stdlib ste-lint.py."
    }
  ]
}
```

Each entry pins an exact Git commit SHA in `ref` so upstream script changes never land silently. An optional `subpath` field also supports third-party skills nested inside larger monorepos.

A zero-dependency [Python](https://www.python.org/) script (`scripts/sync-external.py`) reads this manifest and runs [`git clone`](https://git-scm.com/docs/git-clone) into a gitignored `external/` directory. It checks out the pinned commit and checks that `SKILL.md` exists. Running `--check` checks all third-party folders against the manifest without changing files.

```mermaid
flowchart TB
    Manifest["external-skills.json (pinned commit SHAs)"] --> Sync["scripts/sync-external.py"]
    Sync --> ExtDir["external/asd-ste100/ (gitignored)"]
    BlogCheck["skills/blog-editor/scripts/blog-check.py"] -.->|"relative ../external/ lookup"| ExtDir
    ExtDir --> Lint["scripts/ste-lint.py (0 hard violations)"]
```

## Feeding Four Runtimes from One Repository

With first-party skills in `skills/` and pinned third-party skills in `external/`, one repository serves every runtime I use:

```mermaid
flowchart TB
    Hub["GitHub: tohweizhong/agent-skills"]

    subgraph LocalAgy["Local Antigravity (macOS / Linux)"]
        SkillsJson["~/.gemini/config/skills.json (live git clone)"]
        PluginInstall["Optional: agy plugin install (root plugin.json)"]
    end

    subgraph RemoteAgy["Remote Antigravity (Cloud Linux)"]
        DirectClone["Default: git clone + sync-external.py"]
        ZipUpload["Optional: pack-skills.py -> Plugins > Skills ZIP"]
    end

    subgraph OtherHarnesses["Other Local Harnesses"]
        PiOpenCode["pi & opencode (same skills/ + external/ dirs)"]
    end

    Hub --> LocalAgy
    Hub --> RemoteAgy
    Hub --> OtherHarnesses
    LocalAgy ~~~ RemoteAgy
    RemoteAgy ~~~ OtherHarnesses
```

- **Local Antigravity (live clone):** My `~/.gemini/config/skills.json` now registers both `skills/` and `external/` from the same clone:

```json
{
  "entries": [
    { "path": "~/Documents/coding/dev-bootstrap/skills" },
    { "path": "~/Documents/coding/agent-skills/skills" },
    { "path": "~/Documents/coding/agent-skills/external" },
    { "path": "~/Documents/coding/wc3-cli/skills" }
  ]
}
```

- **Fresh machines via `plugin.json`:** Adding a root `plugin.json` (Antigravity's bundle manifest) lets a brand-new Linux workstation install all first-party skills with one command:

```bash
agy plugin install https://github.com/tohweizhong/agent-skills.git
```

The manifest stays minimal:

```json
{
  "name": "wz-agent-skills",
  "displayName": "wz Agent Skills",
  "version": "0.1.0",
  "description": "Portable AI coding agent skills for Antigravity, pi, and opencode: context auditing, wz.log blog publishing, Go OSS CI/release shipping, pair-learning, and remote session closeout.",
  "repository": "https://github.com/tohweizhong/agent-skills"
}
```

- **Remote Antigravity (`agy-remote`):** Cloud containers only pre-load skills from two snapshotted places at startup: the attached repo's `.agents/skills/` folder and personal ZIPs uploaded under **Plugins > Skills**. That boundary protects startup latency, prompt-cache prefixes, and supply-chain trust. For my own workflow, I skip manual ZIP re-uploads and tell any Remote session to clone `tohweizhong/agent-skills` into `/tmp/agent-skills` and run `scripts/sync-external.py`. I still kept `scripts/pack-skills.py` as an optional helper if I ever want `/slash` pre-loading via **Plugins > Skills**.
- **Other harnesses (`pi` and `opencode`):** Both tools read the same `SKILL.md` folder format, so pointing them at `skills/` and `external/` shares one source of truth.

## Design Trade-Offs and Real Migration Catches

Separating intentional trade-offs from real migration issues made the architecture easier to maintain.

### Intentional Trade-Offs

- **Direct GitHub clone over Remote ZIP uploads:** Cloning `agent-skills` inside a Remote session stays live off `main` with zero re-upload chores. The trade-off is typing one instruction instead of a pre-loaded `/slash` command.
- **Separate `closeout` and `remote-closeout`:** Splitting local workstation checks from cloud git/PR handoffs keeps both skills short and prevents failed local API calls in cloud sessions.
- **Never mix `plugin.json` and `skills.json` on one machine:** Installing the plugin and listing the clone in `skills.json` on the same machine double-loads every skill stub.

### Real Migration Catches

1. **Hardcoded paths inside `blog-check.py`:** Moving `blog-editor` out of `dev-bootstrap` broke two local assumptions in its validator script: a hardcoded `DEFAULT_REPO` path and a hardcoded `~/.gemini/config/skills/asd-ste100/scripts/ste-lint.py` path. I replaced both with an upward directory walk for `hugo.toml` plus relative lookup across `../external/asd-ste100/`, sibling skill folders, and `$STE_LINT`.
2. **Duplicate `asd-ste100` stubs on disk:** Adding `agent-skills/external` to `skills.json` before removing my old `~/.gemini/config/skills/asd-ste100` clone caused both copies to appear in `inspect-setup.py`. Removing the old clone dropped always-on stubs to `~1,313 / 20,000` tokens across `12` skills (`~6.6%` of budget):

```text
=== Antigravity Setup Audit (~/agent-skills) ===
Always-on Rules:        ~0 / 20,000 tok (0 file(s))
Always-on Skill Stubs:  ~1,313 / 20,000 tok (12 skill(s))
On-demand Skill Bodies: ~23,321 tok (0 tok until triggered)
Plugins: 2 | MCP Servers: 0 | Hooks: 0

No token-bloat warnings detected.
```

3. **Remote sessions cannot rename conversations programmatically:** Local sessions call Antigravity's localhost `ConversationService` (`ANTIGRAVITY_LS_ADDRESS`), which does not exist in cloud Remote containers. Instead of failing, `remote-closeout` prints a suggested title inside the handoff summary for a quick manual rename.

## Learnings and Next Steps

Auditing real session transcripts before building skills kept the hub focused. Five first-party skills and one pinned third-party skill now cover my blog workflow, Go releases, pair-learning, context audits, and remote closeouts. All 12 loaded skills still use under `7%` of the customization token budget.

Next milestones include:

- **Dogfooding on `agy-remote`:** Run `git clone` + `sync-external.py` inside my next cloud coding session to test `remote-closeout` and `oss-ship` end-to-end.
- **Linux workstation test:** Run `sync-external.py` on a fresh Ubuntu setup to check zero-friction cross-OS bootstrapping.
- **Broader setup write-up:** A follow-up post will cover my full workstation and multi-harness architecture. It will tie together Antigravity, Stenopad, `pi`, `opencode`, and local vs. remote workflows.
