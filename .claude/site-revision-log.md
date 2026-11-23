---
created: 2026-11-23
last_edited: 2026-11-23
tags: [website, log]
---

# Site revision log

Append one entry per change, newest at the bottom. Template is in `.claude/skills/site-revision/SKILL.md` section 5.

## 2026-11-23 Skills evaluation and playbook

- Lane / skill: setup, no site change
- Files: `.claude/skills/site-revision/SKILL.md`, `.claude/skills-evaluation.md`
- Result / follow-ups: decide on pruning unused skills; run `/impeccable document` once.

## 2026-11-23 Scoped security check and CI hardening

- Lane / skill: E / `security-audit` (guidance mode; workflows, lockfiles, third-party scripts, published content, git history)
- Files: 11 workflows in `.github/workflows/` gained explicit `permissions:` blocks (read by default; write only for `prettier-html`, `update-citations`, PR comments, and a split-out `dispatch` job in `prettier.yml`); `fjogeleit/yaml-update-action` pinned to `dffe9a5` (v0.17.0, identical to `main` at pin time); `purgecss@9.1.0`, `prettier@3.8.1`, `diff2html-cli@5.2.15` pinned; `prettier.yml` uses `npm ci`; `.playwright-cli/` gitignored
- Viewports checked: n/a (no site change)
- Result / follow-ups: Kevin to set repo Actions default to read-only and enable Dependabot alerts; rotate Tavily key in `~/.claude/settings.json`; pip installs (`requirements.txt`, `nbconvert`) still unpinned; gems not audited (no bundler-audit); console error `determineComputedTheme is not defined` in `common.js` for the revision phase
- Commit: see git log
