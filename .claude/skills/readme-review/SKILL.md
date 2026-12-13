---
name: readme-review
description: Final quality gate for the profile repo — runs the validation checklists of the other project skills on whatever changed, then checks links, accessibility, privacy, security and consistency across README, SVGs and workflows, and reports pass/fail findings by severity. Use before declaring any README, asset or workflow change complete, before a commit, or when the user asks to review, audit or QA the profile.
---

# README review

This skill reviews and reports. Fix only what the user asks you to fix.

## Procedure

1. Scope the review with `git status --short` and `git diff` (or the whole repo if asked).
2. For each changed area, run that skill's **Validation** section; don't duplicate it here:
   - `README.md` → `readme-design` and `profile-content`
   - `assets/` → `svg-design` and `profile-content` (for text in the SVG)
   - `.github/workflows/` → `github-actions`
3. Run the cross-cutting checks below.
4. Report using the format below.

## Cross-cutting checks

**Links**
- Check each URL: `curl -s -o /dev/null -L -w '%{http_code}' <url>`.
- Sites that block bots (LinkedIn returns 999) are *unverifiable*, not broken.
- Raw `output`-branch URLs exist only after the workflow has run; note this.
- Every relative path exists.

**Accessibility**
- `alt` text describes the image (not "image" or "badge").
- Link text is meaningful (no "click here"); heading levels are sequential.
- No information is conveyed by colour alone; emoji never replace words.

**Privacy and security**
- Emails: only the public personal address or GitHub noreply.
- No phone numbers.
- No tokens: `ghp_`, `github_pat_`, `AKIA`, `-----BEGIN`.
- No internal hostnames or unreleased project names.
- No CV text pasted wholesale.
- `git status` shows no reference documents and no files forced past `.gitignore`.

**Originality**
- No asset is copied from or byte-identical to the design reference repo.

**Consistency**
- The headline is identical in README, banner `<title>`/`<desc>` and `alt` text.
- Technology names match between badges and prose.
- URLs use `astikaist`, `master` and `output`.

**Git**
- `git config user.email` is the noreply address.
- Only intended files changed.
- README sections not in scope were preserved.

```sh
grep -rnE 'ghp_|github_pat_|AKIA[0-9A-Z]{16}|-----BEGIN' --exclude-dir=.git --exclude-dir=.claude .
grep -rnoE '[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}' --exclude-dir=.git --exclude-dir=.claude .
[ -d assets ] && shasum assets/* ../rhellokitty-main/assets/* 2>/dev/null | awk '{print $1}' | sort | uniq -d
git config user.email
```

## Report format

```
## Review: <scope>

| Area | Result | Notes |
| --- | --- | --- |
| Design / Content / SVG / Workflows / Links / A11y / Privacy / Consistency | pass · fail · n/a | … |

### Findings
- [blocker] path:line — issue — suggested fix
- [warn] …
- [nit] …
- [unverifiable] … — how the user can check it

### Manual checks after push
- github.com/astikaist in light and dark theme, and in a narrow window
```

Severity:
- **blocker**: privacy leak, false or unsourced claim, broken image, insecure or unpinned workflow, artificial activity.
- **warn**: accessibility gap, inconsistency, oversized asset.
- **nit**: style.
