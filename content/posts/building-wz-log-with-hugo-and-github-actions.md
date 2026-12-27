---
title: "Building wz.log with Hugo, GitHub Pages, and GitHub Actions"
date: 2026-12-27T20:25:00+08:00
location: "Singapore"
tags: ["devops", "github-actions"]
summary: "How I built wz.log with Hugo, GitHub Pages, and GitHub Actions as a first DevOps workflow exercise."
draft: false
---

This blog started as a short note on my scratchpad. I wanted a public place on GitHub to document my engineering work and DevOps experiments for posterity. Building the site became the first GitHub Actions workflow to understand and record.

## How a GitHub blog works

GitHub Pages serves static HTML and CSS files. GitHub Actions builds those files and deploys them on every push to `main`.

Browsers render HTML, not raw Markdown. A **Static Site Generator (SSG)** sits in the middle and converts Markdown files into a static site:

```mermaid
flowchart LR
    A["content/posts/*.md"] --> B["Hugo (GitHub Actions)"]
    B --> C["public/ (HTML, CSS, RSS)"]
    C --> D["GitHub Pages"]
```

This design needs no backend server and no database. You also keep generated HTML out of git.

### Why Hugo and PaperMod

- **No dependency rot:** Hugo runs as a single Go binary. There is no `node_modules` directory to break later.
- **Plain-text posts:** Each post lives in `content/posts/` as a Markdown file with YAML frontmatter (`title`, `date`, `tags`, `draft`). An AI assistant can write and commit posts directly from a session.
- **Built-in features:** The [PaperMod](https://github.com/adityatelange/hugo-PaperMod) theme provides light and dark modes, syntax highlighting, tags, archives, and client-side search.

### Why `tohweizhong.github.io` for the repository name

GitHub Pages maps repository names directly to URLs:

- `<username>.github.io` publishes at the root URL (`https://tohweizhong.github.io/`).
- Any other repository name publishes at a subpath (`https://tohweizhong.github.io/<repo>/`).

Using `tohweizhong.github.io` gives a short root URL with no subpath. You can still attach a custom domain later without changing the repository layout.

## Why GitHub Actions instead of legacy Jekyll mode

GitHub Pages still supports a legacy **"Deploy from a branch"** mode built around **Jekyll**. Jekyll is an older Ruby-based static site generator that GitHub originally bundled directly into GitHub Pages. In that mode, GitHub runs Jekyll on its own servers whenever you push Markdown to a branch.

Switching the Pages source to **"GitHub Actions"** gives two clear benefits for learning DevOps:

- You choose your own build tool instead of Jekyll and its fixed plugin list.
- You store the full CI/CD workflow in `.github/workflows/deploy.yml`, so you see and control every step.

## Anatomy of `.github/workflows/deploy.yml`

The workflow uses four core DevOps concepts.

### 1. Triggers (`on`)

```yaml
on:
  push:
    branches: ["main"]
  workflow_dispatch:
```

Every push to `main` starts the workflow. Adding `workflow_dispatch` also adds a manual **"Run workflow"** button in the GitHub Actions UI. You can test a deploy without pushing an empty commit.

### 2. Least-privilege permissions and OIDC (`permissions`)

```yaml
permissions:
  contents: read
  pages: write
  id-token: write
```

The workflow does not use a long-lived Personal Access Token or deploy key. Instead, `id-token: write` lets GitHub Actions mint a short-lived **OIDC** token. That token authorizes `actions/deploy-pages` to publish the site while repository contents stay read-only.

### 3. Concurrency control (`concurrency`)

```yaml
concurrency:
  group: "pages"
  cancel-in-progress: false
```

If two commits arrive back-to-back, the second run waits in a queue. Setting `cancel-in-progress: false` lets an active production deploy finish cleanly.

### 4. Separate `build` and `deploy` jobs

Splitting the workflow into two jobs (`build`, then `deploy` via `needs: build`) matches real production pipelines.

The **`build` job** runs four steps:

1. Check out the repository with `submodules: recursive` so Git fetches the `themes/PaperMod` submodule.
2. Download a pinned Hugo Extended binary (`HUGO_VERSION: 0.173.1`) from GitHub Releases for reproducible builds.
3. Run `hugo --gc --minify` to compile the static site into `public/`.
4. Upload `public/` as a build artifact with `actions/upload-pages-artifact@v3`.

The **`deploy` job** runs after `build` succeeds:

1. Target the `github-pages` environment so GitHub tracks deployment history and displays the live URL.
2. Publish the uploaded artifact with `actions/deploy-pages@v4`.

## First real CI catch

The first push to `main` failed in the `build` job after 8 seconds:

![GitHub Actions build failure displaying the removed languageCode config key and skipped deploy job](/images/first-ci-catch.jpg)

```text
ERROR deprecated: project config key languageCode was deprecated in Hugo v0.158.0 and subsequently removed. Use locale instead.
```

Because `deploy` specifies `needs: build`, GitHub Actions skipped the `deploy` job automatically. The broken configuration never reached production.

Replacing `languageCode = "en-us"` with `locale = "en-us"` in `hugo.toml` fixed the error. Pinning `HUGO_VERSION: 0.173.1` in `.github/workflows/deploy.yml` also ensured the exact same Hugo version ran on every build.

## What comes next

With the baseline workflow in place, I plan to add three DevOps upgrades:

- **PR build checks:** Run `hugo --gc --minify` on pull requests without deploying, so broken frontmatter fails before merge.
- **Automated style checks:** Run Markdown linting and an ASD-STE100 linter (`ste-lint.py`) in GitHub Actions.
- **Publishing skill:** Create an Agy workflow that drafts posts from Stenopad notes and coding sessions.
