---
name: readme-design
description: Layout and markup for the GitHub profile README.md — section order, visual hierarchy, GitHub-safe HTML, tech-stack badges (shields.io and custom), light/dark image switching, stats-card placement and mobile rendering. Use when creating, restructuring or restyling README.md, adding or changing badges, or embedding images and stats cards. Not for the wording itself (profile-content) or drawing SVGs (svg-design).
---

# README design

Owns how `README.md` is structured and rendered. Words come from `profile-content`; custom images come from `svg-design`.

## Layout principles

- A visitor should get who / what / proof / contact within the first screen.
- Suggested order (adapt, don't force): banner → headline and contact badges → short intro → focus areas or highlights → tech stack → research/publication → GitHub stats → connect.
- One primary visual (the banner). Every external image is a request that can fail or slow the page; keep them few.
- `##` for sections, `###` for subsections, no skipped levels. Don't put images inside headings.
- No commented-out leftovers or placeholder sections in a finished README.

## GitHub HTML subset

Reliable: `<p align>`, `<div align>`, `<img src alt width height>`, `<a href>`, `<picture>` + `<source media srcset>`, `<table>`/`<tr>`/`<td width align>`, `<details>`/`<summary>`, `<br>`, `<sub>`, `<sup>`, `<kbd>`.

Stripped or unusable: `<style>`, `<script>`, `<iframe>`, inline `<svg>`, `style=`, `class=`, event handlers. `id`s get a `user-content-` prefix.

- Leave a blank line between an HTML block and following Markdown, or the Markdown won't be parsed.
- Escape `&` as `&amp;` inside attribute URLs.

## Light and dark themes

- Theme-specific images: use `<picture>` with a dark `<source media="(prefers-color-scheme: dark)">`, a light source, and an `<img>` fallback with `alt`.
- Theme-neutral images (own opaque background, e.g. the banner) need no switching.
- Don't rely on `@media (prefers-color-scheme)` *inside* an SVG to follow GitHub's theme; browsers don't apply it consistently to `<img>`. Avoid the legacy `#gh-dark-mode-only` fragment.
- Check every transparent image against `#ffffff` and `#0d1117`.

## Badges

- Static shields.io: `https://img.shields.io/badge/<Label>-<bgHex>?style=<style>&amp;logo=<slug>&amp;logoColor=<hex>`. In the label, space → `_`, `-` → `--`, `_` → `__`.
- One `style` and one background colour per badge group; brand colour goes in `logoColor`. Background must come from the brand tokens in CLAUDE.md.
- If a logo's official colour is below 3:1 contrast against the badge background, use the `text` token for `logoColor` instead.
- Verify every `logo` slug on simpleicons.org. If a slug is missing, omit the logo or request a custom badge from `svg-design`, matched in height and typography.
- `alt` = technology name. Only technologies approved by `profile-content` (CV-backed).
- Group badges by category; keep the total around 25 or fewer.
- Contact badges link to real destinations; `mailto:` uses the public personal email only.

## Images and paths

- Repo assets: relative `./assets/<name>.svg`.
- Workflow outputs: `https://raw.githubusercontent.com/astikaist/astikaist/output/<file>.svg`.
- Banner `width="100%"`. Stats cards: a two-column `<table>` with `width="50%"` cells, or stacked.
- Every `<img>` has meaningful `alt`; purely decorative images use `alt=""`.

## Mobile

- Tables wider than two columns overflow on phones; prefer stacked content.
- Avoid fixed pixel widths above ~400 for side-by-side items. Long badge rows may wrap — that's fine.

## Validation

- [ ] No stripped tags or attributes.
- [ ] Every `<img>` has `alt`; every relative path exists.
- [ ] HTML blocks separated from Markdown by blank lines; no leftover comments.
- [ ] Each image is theme-neutral or switched with `<picture>`.
- [ ] Badge slugs verified; one style per group.
- [ ] Heading levels sequential.
- [ ] After push, check on github.com in light, dark and a narrow window (local previews differ from GitHub).

```sh
grep -nE '<(style|script|iframe)|[[:space:]](style|class)=' README.md
grep -oE '<img[^>]*>' README.md | grep -v 'alt='
grep -oE '\./assets/[^")]+' README.md | while read -r p; do [ -f "$p" ] || echo "missing: $p"; done
grep -n '<!--' README.md
```
