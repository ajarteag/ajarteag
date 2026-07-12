# Agent Guide — GitHub Profile README

This repo holds Alejandro Arteaga's GitHub profile README. It is a **generated
artifact**: the canonical content lives in the private `ajarteag/capitalism` repo and
arrives here via `presence-sync`-labeled issues opened by that repo's automation. The
`presence-sync` workflow turns each issue into a reviewable PR.

## Hard rules

1. **Use only content present in the sync issue body. Never invent facts** — no roles,
   dates, projects, links, skills, or claims that are not in the issue body. If a
   template section has no matching content, omit the section.
2. Regenerate `README.md` **in full** from the issue body on every sync — do not merge
   with or preserve pieces of the old README.
3. Never merge PRs. A human reviews and merges every change.
4. Plain Markdown only — no external badge/stats services, no images, no HTML beyond
   the generated-file comment.

## README template

Generate `README.md` with exactly this structure, in this order:

1. The generated-file HTML comment (first line):
   `<!-- Generated from ajarteag/capitalism presence-sync. Do not hand-edit; changes are overwritten on the next sync. -->`
2. `# Alejandro Arteaga`
3. The **Headline** from the issue body, bolded, as a standalone line.
4. The **About** paragraphs, verbatim.
5. `## Featured Projects` — one `### [Name](repo-url)` per project with its bullets.
6. `## Skills` — the skills list in the given display order, comma-separated prose.
7. `## Links` — bullets for Portfolio, LinkedIn, Email (omit the GitHub link — this
   page is already on GitHub).

## Tone

First person, plain, concrete. Match the wording in the issue body — light copy-edit
for flow is fine; changing meaning or adding emphasis is not.

## Phase 2 — bio apply (only when the issue body contains the line `apply-bio: enabled`)

Until that flag appears, do **not** write `bio.txt` even though the issue body includes
a `## GitHub Bio` section. When enabled: write `bio.txt` containing exactly that
section's single line (≤160 chars, single trailing newline). The `apply-bio.yml`
workflow PATCHes the account bio from that file after merge.
