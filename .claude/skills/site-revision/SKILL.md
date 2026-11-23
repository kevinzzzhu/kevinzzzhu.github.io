---
name: site-revision
description: Playbook for revising Kevin's al-folio personal website (content updates, design refinement, new pages, audits). Use at the start of any session that edits this repo, or when the user says "revise the site", "update my website", or "/site-revision". Routes each request to the right installed skill and logs the change.
created: 2026-11-23
last_edited: 2026-11-23
tags: [website, workflow, skills, al-folio]
---

# Site revision playbook

Repo: al-folio (Jekyll) personal site. Shared rules live in `AGENTS.md`; this file only routes work and keeps a trail.

## 0. Classify the request first

Pick exactly one lane. Do not load design skills for lane A.

| Lane                       | Examples                                                               | Tools                                                                                                  |
| -------------------------- | ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| A. Content                 | about, CV (`_data/cv.yml`), news, `_projects/`, publications, teaching | Plain edits. Follow `.github/instructions/markdown-content` and `yaml-configuration`. No design skill. |
| B. Refine existing design  | spacing, type, colour, dark mode, responsive bugs, motion              | `/impeccable <command> <target>` (see lane table below)                                                |
| C. New page or section     | a new project showcase, landing-style page                             | `/impeccable shape` then build; or `/hallmark <prompt>` for a standalone page                          |
| D. Audit                   | a11y, perf, responsiveness, SEO                                        | `/impeccable audit`, existing `lighthouse_results/`, `SEO.md`                                          |
| E. Security / deps         | workflows, Gemfile, npm deps                                           | `/security-audit` scoped to `.github/` and dependency files. Never the full workflow unless asked.     |
| F. Broken build or odd bug | Jekyll/Sass/Liquid errors                                              | `/diagnosing-bugs`                                                                                     |

Lane B commands: `critique` (judge), `polish` (final pass), `typeset`, `layout`, `colorize`, `quieter`, `bolder`, `distill`, `adapt` (responsive), `animate`.

## 1. Rules that prevent bad outcomes

- One design skill per page per session. Impeccable and Hallmark have conflicting floors (Hallmark bans uppercase labels and middle-dot meta; Impeccable does not). Do not stack them.
- Do not use `design-taste-frontend` here. It targets company marketing sites (hero entrance, one section per screen) and its Stop hook runs a gate on every turn while loaded.
- Hallmark is for new pages only. Use `/hallmark redesign <path>` only when the user explicitly wants a full replacement look.
- Impeccable "refinement preserves; redesign replaces": say which one is intended before editing. Ask before changing factual copy (degrees, dates, affiliations, publications).
- Customise through `_sass/`, `_config.yml`, `_data/`, and page front matter before touching theme internals in `_layouts/` or `_includes/`, so upstream al-folio updates stay mergeable.
- Copy rules: English, no em dashes, no "not just X" constructions, no invented metrics or claims.

## 2. Standard loop (every change)

1. **Baseline.** Start the site (`docker compose up`, http://localhost:8080; Docker Desktop must be running). Screenshot the target page at 1440, 768 and 390 wide, light and dark, using the built-in browser.
2. **Plan in one line.** State lane, skill, files, what "done" looks like. For lane C or a redesign, run `/grilling` on the brief first.
3. **Edit** the smallest set of files.
4. **Verify.** Rebuild, re-screenshot the same views, check the console for errors. For design work, run `/impeccable polish` last.
5. **Format.** `npx prettier <changed files> --write`.
6. **Log.** Append an entry to `.claude/site-revision-log.md` (template below).
7. **Commit.** One request, one commit: `<type>: <description>` with type feat/fix/refactor/docs. Do not push. Stay on the current branch.

## 3. One-time setup worth doing

- `/impeccable document` then `/impeccable init`: writes `DESIGN.md` and `PRODUCT.md` so later sessions load the site's real tokens and audience instead of re-deriving them. Ask Kevin before the first run, since it adds files at the repo root. Impeccable's launcher may download a binary on first run.
- Pin the audience in `PRODUCT.md`: academic and recruiter visitors, mode "Read/Experience", portfolio of HCI/ML research. Tone: quiet, precise, informal.

## 4. New-session opening prompt (copy as is)

> Revise my personal website. Read `.claude/skills/site-revision/SKILL.md` and `.claude/site-revision-log.md` first. Lane: <A-F>. Goal: <one sentence>. Pages: <paths>. Do not push.

## 5. Log entry template (`.claude/site-revision-log.md`)

```
## YYYY-MM-DD <short title>
- Lane / skill:
- Files:
- Viewports checked:
- Result / follow-ups:
- Commit:
```
