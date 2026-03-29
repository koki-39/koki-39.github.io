# Blog Design Spec

**Date:** 2026-03-29
**Status:** Approved

## Overview

A personal bilingual (Chinese + English) blog combining technical articles and life essays. Built with Hugo + PaperMod theme, deployed to GitHub Pages via GitHub Actions. Articles are written in Obsidian and manually copied into the repository.

## Architecture

```
blog/
├── .github/workflows/
│   └── deploy.yml             # GitHub Actions: build and deploy to gh-pages
├── config/
│   ├── _default/
│   │   └── hugo.toml          # Main config (site name, languages, features)
│   ├── languages/
│   │   ├── zh.toml            # Chinese language config
│   │   └── en.toml            # English language config
├── content/
│   ├── zh/                    # Chinese content (manually copied from Obsidian)
│   │   ├── posts/
│   │   └── about.md
│   └── en/                    # English content
│       ├── posts/
│       └── about.md
├── static/
│   └── images/                # Image assets
├── themes/
│   └── PaperMod/              # Added as git submodule
└── docs/
    └── superpowers/specs/     # Design documents
```

## Multi-Language Support

- Hugo native multi-language mode with `defaultContentLanguage = "zh"`
- Navigation bar shows a language switcher button (中文 / English)
- Articles are linked across languages via `translationKey` in front matter:

```markdown
---
title: "文章标题"
date: 2026-03-29
translationKey: "article-slug"   # same value in both zh and en versions
---
```

- If no translation exists for an article, the language switcher falls back to the target language's homepage.

## Features

| Feature | Implementation |
|---------|---------------|
| Categories | Hugo native Taxonomy; PaperMod auto-generates category pages |
| Tags | Hugo native Taxonomy; PaperMod auto-generates tag cloud |
| Search | PaperMod built-in Fuse.js client-side search (no backend required) |
| RSS | Hugo auto-generates `/index.xml`; separate feeds per language |
| Code highlighting | Hugo built-in Chroma (100+ languages) |
| Math formulas | KaTeX via custom partial in `layouts/partials/extend_head.html` |
| Image gallery | Hugo shortcode; images stored in `static/images/` |
| Bilingual UI | Hugo native i18n; PaperMod language switcher in navbar |
| Article sorting | Sorted by `date` front matter field, descending (Hugo default) |

## Obsidian → Hugo Workflow

1. Write article in Obsidian (standard Markdown)
2. Copy `.md` file to `content/zh/posts/` or `content/en/posts/`
3. Convert image syntax: `![[image.png]]` → `![](../images/image.png)`
4. Ensure front matter includes `date` and `translationKey`
5. `git push` → GitHub Actions builds and deploys automatically

**Note:** All Markdown syntax except Obsidian's wiki-style image links (`![[...]]`) is fully compatible with Hugo. This is the only manual conversion step needed.

## Deployment

- **Source branch:** `main` (all source files)
- **Deploy branch:** `gh-pages` (build output, managed by GitHub Actions)
- **Build time:** ~30–60 seconds after push
- **Local preview:** `hugo server` for live preview before pushing

### GitHub Actions Flow

```
git push → main branch
  → GitHub Actions triggered
  → Install Hugo
  → hugo build → generates public/ directory
  → Push public/ to gh-pages branch
  → GitHub Pages serves from gh-pages
```

## Front Matter Template

```markdown
---
title: "Article Title"
date: YYYY-MM-DD
categories: ["tech"]          # or ["life"]
tags: ["tag1", "tag2"]
translationKey: "article-slug"
draft: false
---
```
