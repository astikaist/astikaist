---
name: github-actions
description: Design, write and audit GitHub Actions workflows for the profile — contribution-graph animations, streak and stats cards, other generated SVGs — with least-privilege permissions, SHA-pinned actions, safe secret handling, output-branch publishing and no artificial contribution activity. Use when creating, editing, debugging or reviewing anything in .github/workflows/, or when deciding whether a stats feature needs a workflow at all.
---

# GitHub Actions

## Before adding a workflow

- Each workflow must produce something the README shows. No workflow without a consumer.
- Prefer generating SVGs in this repo over hot-linking public stats endpoints, which are rate-limited and often down.
- Evaluate a third-party action before use: recent releases, active maintenance, licence, readable `action.yml` and entrypoint, and the token scope it needs. Prefer actions that write files locally and leave the push to us.

## Hard rules

1. **No artificial activity.** Never create commits, issues or PRs whose purpose is to keep a streak or fill the contribution graph: "keepalive"/"daily activity" workflows, empty commits, commit-graph art. Generated files are committed by `github-actions[bot]` to the `output` branch only.
2. **Scheduled workflows pause after 60 days without repo activity.** That's accepted. Re-enable them manually in the Actions tab; never "fix" it with keepalive commits.
3. **Least privilege.** Top-level `permissions: {}`. Grant per job only what it needs (`contents: write` only for jobs that push).
4. **Pin every action to a full 40-character commit SHA**, with a version comment: `uses: owner/repo@<sha> # v1.2.3`. Never `@main`, `@master`, `@latest` or a bare tag. Resolve the SHA with `git ls-remote https://github.com/owner/repo 'refs/tags/v1.2.3^{}' 'refs/tags/v1.2.3'` (prefer the `^{}` line if present).
5. **Secrets.** Use `secrets.GITHUB_TOKEN`. Add another token only when unavoidable: fine-grained, minimum scope, stored as a repository secret, with a comment in the workflow explaining why. Never echo secrets or write them to files.
6. **Triggers.** `schedule` (at most daily, off-peak minute, not `:00`) plus `workflow_dispatch`. No `push` triggers for generators. Never `pull_request_target`.
7. **Output.** Push generated files to the `output` branch, not `master`. The README references `https://raw.githubusercontent.com/astikaist/astikaist/output/<file>`.
8. **Robustness.** Every job sets `timeout-minutes`; each workflow has a `concurrency` group; `runs-on: ubuntu-latest`.
9. **Identity.** Username `astikaist`; default branch `master`.

## Template

```yaml
name: Generate contribution graph

on:
  schedule:
    - cron: "17 0 * * *" # daily 00:17 UTC = 07:17 WIB
  workflow_dispatch:

permissions: {}

concurrency:
  group: ${{ github.workflow }}
  cancel-in-progress: true

jobs:
  generate:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    permissions:
      contents: write # push to the output branch
    steps:
      - name: Generate SVGs
        uses: <owner>/<generator>@<40-char-sha> # vX.Y.Z
        with:
          github_user_name: astikaist
      - name: Publish to output branch
        uses: <owner>/<deploy-action>@<40-char-sha> # vX.Y.Z
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

## Anti-patterns seen in reference repos

- A daily "keepalive" commit workflow → violates rule 1.
- `uses: …@main` / `@latest` → violates rule 4.
- Workflow-wide `contents: write`, including jobs that never push → violates rule 3.
- Generators that commit to the default branch on every `push` → violates rules 6 and 7.

## Validation

- [ ] Valid YAML.
- [ ] `permissions: {}` at the top; job permissions minimal and commented.
- [ ] Every `uses:` pinned to a 40-character SHA with a version comment.
- [ ] Triggers are schedule + dispatch only; no `pull_request_target`.
- [ ] Output goes to the `output` branch; no artificial-activity patterns.
- [ ] `timeout-minutes` and `concurrency` present; no secrets printed.
- [ ] After merge: run once via `workflow_dispatch` and confirm the raw URL serves the SVG.

```sh
for f in .github/workflows/*.yml; do ruby -ryaml -e 'YAML.load_file(ARGV[0])' "$f" && echo "ok: $f"; done
grep -nE '^\s*-?\s*uses:' .github/workflows/*.yml | grep -vE '@[0-9a-f]{40}' | grep -v 'uses: \./'
grep -L '^permissions: {}' .github/workflows/*.yml
grep -nE 'pull_request_target|write-all|keepalive|echo .*secrets\.' .github/workflows/*.yml
command -v actionlint >/dev/null && actionlint
```
