---
name: svg-design
description: Create and edit custom SVG assets for the GitHub profile — banners, custom tech badges, dividers — with GitHub-safe markup, accessible titles, consistent typography and brand colours, and legibility in light and dark themes and on mobile. Use when adding or changing any file in assets/, or when a badge is needed for a technology missing from Simple Icons. Not for README layout (readme-design) or workflow-generated stats SVGs (github-actions).
---

# SVG design

## How GitHub shows SVGs

SVGs are rendered as images through `<img>`, so:

- No scripts, links, hover or other interactivity.
- External resources are not loaded: no web fonts (`@import`, `@font-face` URLs), no remote `<image href>`.
- `<style>` inside the SVG works, and so do CSS and SMIL animations.
- `<foreignObject>` is unreliable — don't use it.

## Skeleton

```xml
<svg xmlns="http://www.w3.org/2000/svg" width="1280" height="320" viewBox="0 0 1280 320"
     role="img" aria-labelledby="banner-title banner-desc">
  <title id="banner-title">Astika Istiningrum — Software &amp; Data Engineer</title>
  <desc id="banner-desc">One sentence describing what the image shows.</desc>
  <!-- defs, shapes, text -->
</svg>
```

Every file needs `xmlns`, `viewBox`, `role="img"`, `<title>`, and `<desc>` for anything beyond a badge. Text in `<title>` must match the approved wording from `profile-content`.

## Typography

- Use system font stacks: sans `'Segoe UI', -apple-system, BlinkMacSystemFont, Helvetica, Arial, sans-serif`; mono `ui-monospace, SFMono-Regular, Menlo, Consolas, monospace`.
- Fonts render differently per OS. Leave at least 10% horizontal slack around text; never fit text exactly to a box.
- If text must look identical everywhere (e.g. the name), convert it to paths and keep `<title>`.
- On mobile the banner shrinks to ~28% of its size. In a 1280-wide viewBox, use a headline of 64px or more and a subtitle of 32px or more. Skip small decorative text.

## Conventions

- Files: `assets/kebab-case.svg`; theme variants as `name-light.svg` / `name-dark.svg`.
- Banner: about 4:1 (e.g. 1280×320), displayed at `width="100%"`.
- Custom badges match the shields.io style used in the README: same height (28 for `for-the-badge`, 20 for `flat`), background, font weight and case. Check them side by side with real shields badges.
- Colours come from the brand tokens in CLAUDE.md. Text contrast against its local background is at least 4.5:1 (3:1 for large text).
- Theme: prefer an opaque background (theme-neutral). For transparent assets, make light and dark variants for `<picture>`.
- Animation is optional: at most one subtle loop, inside `@media (prefers-reduced-motion: no-preference)`. The static frame must look complete.
- Size budget: banner ≤ 50 KB, badge ≤ 2 KB. No embedded raster unless justified. Round coordinates to ≤ 2 decimals. Strip editor metadata (`inkscape:`, `sodipodi:`, `data-name`, comments).
- Unique, prefixed `id`s (`banner-glow`, not `a1`).

## Originality

- Compositions are original. Don't trace, recolour or adapt another person's banner or artwork, including the design reference repo. Learn techniques (gradient layering, panel structure, accessible markup), not looks.
- Third-party logos appear only in tech badges, unmodified, in their official colours.

## Preview

Write a throwaway `preview/index.html` (gitignored). Show the asset on `#ffffff` and `#0d1117` at ~830px and ~360px wide, then `open preview/index.html`.

## Validation

- [ ] Parses as XML.
- [ ] Has `<title>` (and `<desc>` for non-badges) with approved wording.
- [ ] No scripts, `<foreignObject>`, event handlers, external URLs or web fonts.
- [ ] Fonts are system stacks or paths; text has slack.
- [ ] Contrast meets the thresholds; legible at 360px width; correct on both theme backgrounds.
- [ ] Within the size budget; no editor metadata.
- [ ] Not byte-identical to or derived from a reference asset.

```sh
xmllint --noout assets/*.svg
grep -nE '<script|<foreignObject|[[:space:]]on[a-z]+=|@import|@font-face|href="https?:' assets/*.svg
grep -L '<title' assets/*.svg
wc -c assets/*.svg
```
