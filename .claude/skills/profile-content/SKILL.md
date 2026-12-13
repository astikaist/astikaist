---
name: profile-content
description: Write and fact-check the words on the GitHub profile — headline, intro, focus areas, highlights, tech-stack lists, research and contact text, and any text placed in SVGs — so they match the latest CV, follow the personal brand voice, and are safe to publish publicly. Use whenever profile text is drafted, edited, shortened, or checked for accuracy, including deciding which technologies get badges.
---

# Profile content

## Sources, in priority order

1. Explicit instructions from the user in the conversation.
2. The latest CV in `../CV/` (newest file; if unclear, ask). Read-only.
3. The current `README.md` (earlier user-written public text).
4. Public pages the user owns: LinkedIn, the IEEE Xplore publication.

Never use the design reference repo as a content source.

## Accuracy rules

- Every factual claim (role, date, employer, technology, metric, publication, certification) traces to a source above.
- Numbers are used verbatim with their qualifiers ("up to", "approximately", "over"). Never round up, combine or extrapolate.
- A technology is listed only if the CV lists it or the CV shows it used in work. Course-only or certificate-only exposure is labelled as such or left out.
- Job titles exactly as in the CV.
- If sources conflict (e.g. README lists something the CV doesn't), list the conflicts for the user. Don't resolve them silently.
- No unsupported qualifiers: "expert", "passionate", "seasoned", or years of experience beyond the CV.

## Safe to publish?

| Never publish | Ask first | Fine |
| --- | --- | --- |
| Phone number, work email, address | Employer, client or business-unit names | Personal email already on the README |
| Unreleased features, internal project names | Internal metrics already in the CV | LinkedIn, GitHub, publication link |
| Contract or employment arrangements | GPA, test scores | City and country |
| Credentials, internal URLs, client data | | Public certifications |

## Voice and style

- First person, active voice, concise. Lead with outcome and tool: "Automated X with Y, cutting Z."
- Intro of three sentences or fewer; bullets of about 20 words or fewer.
- The headline is exactly **Software & Data Engineer** everywhere: README, banner, `alt` and `<title>` text.
- Official casing, one spelling per term: PostgreSQL, BigQuery, React Native, React.js, TypeScript, Apache Airflow, PySpark, Google Cloud (GCP), Document AI, GitHub Actions.
- US English. Emoji: at most one per heading, used in the same pattern throughout.

## Procedure

1. Read the latest CV and the current README.
2. Build a fact sheet *in the conversation only* — never write CV content into a repo file.
3. Draft the text. When presenting it, show each claim's source.
4. List conflicts and ask-first items for the user to decide.
5. After approval, hand the text to `readme-design` or `svg-design`.

## Validation

- [ ] Every claim sourced; no number altered.
- [ ] Tech list is a subset of CV-backed skills.
- [ ] Nothing from the "Never publish" column; "Ask first" items approved.
- [ ] Headline and technology names consistent across README and SVGs.
- [ ] Spelling and grammar checked.

```sh
# Every email must be the public personal one or a GitHub noreply address
grep -noE '[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}' README.md assets/*.svg 2>/dev/null
# Phone-number patterns
grep -nE '(\+62|\b0)8[0-9 -]{8,}' README.md assets/*.svg 2>/dev/null
```
