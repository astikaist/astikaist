# CLAUDE.md

GitHub profile repository for **Astika Istiningrum** (`astikaist`), headline **Software & Data Engineer**.
`README.md` renders on github.com/astikaist. This is a content-and-assets repo: no application code, no package manager, no build step.

> Everything committed here is public — including this file and `.claude/skills/`. Write nothing private in them.

## Architecture

```
README.md              Profile page — the only rendered entry point
assets/                Custom SVGs (banner, custom badges). Create with the first asset.
.github/workflows/     Stats automation. Create with the first workflow.
.claude/skills/        Task-specific instructions (see Skills)
```

- Generated SVGs (contribution graph, stats) are pushed by workflows to the `output` branch, never committed to `master`.
- No Node, frameworks or dependencies in the repo. If a workflow needs tooling, install it inside the runner.

## Conventions

- Default branch is `master` (not `main`). Use it in raw URLs and workflow triggers.
- Git identity for this repo is the GitHub noreply address, set in `.git/config`. Check `git config user.email` before any commit; never commit with a work identity.
- Commit or push only when the user asks. Imperative, prefixed messages: `feat:`, `fix:`, `docs:`, `chore:`.
- English (US). Preserve existing README content unless the task is to change it.

## Rendering constraints

- GitHub-flavoured Markdown plus GitHub's sanitized HTML subset: no `<style>`, `<script>`, `style=`, `class=` or JS.
- Must read well in light and dark themes and at mobile width.
- SVGs are shown as images: no scripts, no external fonts or images, no interactivity.

Details: `readme-design`, `svg-design`.

## Branding

- Headline, used identically everywhere: **Software & Data Engineer** · Jakarta, Indonesia.
- Positioning: data engineering and automation, full-stack web/mobile, applied AI; research background in computer vision.
- Tone: professional, concise, factual, first person. Emoji sparingly and consistently.
- Visual identity is original ("Midnight Plum"). Use only the tokens below; propose additions here before using a new colour.
- Never reuse another person's identity, copy, banner composition, palette or artwork — including the design reference repo.

| Token | Value | Use |
| --- | --- | --- |
| `bg` | `#1C1A2E` | Banner background, badge background |
| `surface` | `#2A2640` | Panels, borders, node fills |
| `text` | `#F4F1FA` | Headline text (15.2:1 on `bg`) |
| `muted` | `#B4ADC9` | Secondary text (7.9:1) |
| `primary` | `#A78BFA` | Subtitle, lane lines, highlights (6.2:1) |
| `accent` | `#FBBF24` | One small focal element per asset (10.2:1) |
| `font-sans` | `'Segoe UI', -apple-system, BlinkMacSystemFont, Helvetica, Arial, sans-serif` | Headlines, body |
| `font-mono` | `ui-monospace, SFMono-Regular, Menlo, Consolas, monospace` | Role line, technical detail |

- Motif: a data-pipeline graph (nodes and edges) in `primary`, flowing into a single `accent` node.
- Badges: `bg` background with each technology's official logo colour.
- Contribution snake (generated, `output` branch), empty cell → highest level, then snake:
  - dark: `#2A2640`, `#4C3F7A`, `#6D5BB5`, `#8B74E0`, `#A78BFA`; snake `#FBBF24`
  - light: `#EDE9F6`, `#D4C8F7`, `#B9A4F5`, `#9B7EEB`, `#7C5CD6`; snake `#D97706`

## Content accuracy

- The latest CV in `../CV/` is the source of truth for roles, dates, skills, metrics and achievements.
- If README and CV disagree, flag it to the user; don't silently pick one.
- No invented or inflated claims, numbers, titles, years or skills. Details: `profile-content`.

## Privacy and security

- Never publish: phone number, work email, home address, credentials, internal URLs, confidential client or project details, unreleased features.
- Naming employers or clients on the profile requires explicit user approval.
- Never commit secrets. Workflows use `GITHUB_TOKEN`; any other token lives in repository secrets.
- No artificial contribution activity: no keepalive or streak commits, commit-graph art, or scheduled dummy commits.

## External references (read-only, outside the repo)

| Path | Use |
| --- | --- |
| `../CV/` | Latest CV (newest file) — source of truth for facts |
| `../rhellokitty-main/` | Another developer's profile repo — reference for techniques only (badge style, SVG structure, workflow layout) |

Never copy, move or commit their contents. Don't use other local paths unless the user provides them.

## Workflow

1. Load the skill(s) for every area the task touches.
2. For content or design changes, propose before writing.
3. Edit.
4. Run `readme-review` before reporting the change as done.
5. The user reviews the diff; commit only on request.

## Skills (`.claude/skills/`)

| Skill | Use when |
| --- | --- |
| `readme-design` | README layout, sections, HTML, badges, light/dark images |
| `svg-design` | Creating or editing files in `assets/` |
| `profile-content` | Writing or checking any profile text or claim |
| `github-actions` | Anything in `.github/workflows/` |
| `readme-review` | Final QA before a change is called done |

- A task can need several skills (e.g. a banner with a tagline = `svg-design` + `profile-content`).
- Each skill owns its topic. Put new detailed rules in the owning skill, not here; keep this file to project-wide rules.
