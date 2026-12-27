# wz.log

Personal DevOps, engineering notes, and build log hosted on GitHub Pages at **https://tohweizhong.github.io/**.

## Stack
- **Static site generator:** [Hugo](https://gohugo.io/) + [PaperMod](https://github.com/adityatelange/hugo-PaperMod) theme (git submodule in `themes/PaperMod`)
- **CI/CD & hosting:** GitHub Actions (`.github/workflows/deploy.yml`) → GitHub Pages

## Adding a post
Create a Markdown file under `content/posts/<slug>.md` with frontmatter:

```markdown
---
title: "Post title"
date: 2026-12-27T20:30:00+08:00
tags: ["devops"]
draft: false
---
```

Commit and push to `main` — GitHub Actions builds `public/` and deploys automatically.
