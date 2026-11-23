---
created: 2026-11-23
last_edited: 2026-11-23
tags: [skills, evaluation, website]
---

# Installed skills: evaluation (51 in `~/.claude/skills/`, 2026-11-23)

Fit is judged against Kevin's actual work: an al-folio academic site, HCI/ML research, tutoring, Python/React projects. Nothing here was run; judgments come from each skill's SKILL.md and the repo.

## Tier 1: use regularly

| Skill               | Use for                                                    | Caveat                                                                       |
| ------------------- | ---------------------------------------------------------- | ---------------------------------------------------------------------------- |
| impeccable          | Critique, audit, polish, type/layout/colour on the site    | Writes `PRODUCT.md`/`DESIGN.md`; launcher may download a binary on first run |
| diagnosing-bugs     | Jekyll/Sass/Liquid build failures, odd rendering           | None                                                                         |
| grilling / grill-me | Stress-test a redesign brief, research plan, paper outline | Conversational; costs time, not tokens                                       |
| pr                  | PR bodies                                                  | Only if you open PRs                                                         |
| research            | Primary-source reading notes saved to a repo file          | Writes Markdown into the repo                                                |
| handoff             | Carry context to a fresh session                           | None                                                                         |
| writing-for-agents  | Editing `AGENTS.md`/`CLAUDE.md`/skills                     | Your rule: never edit CLAUDE.md without confirmation                         |
| lieflat-charts      | Charts for IMPSY or PickNPlay result pages                 | Pre-existing; fits research visuals                                          |
| prompt-architect    | Prompt and agent-brief design                              | Pre-existing                                                                 |

## Tier 2: situational

| Skill                                                                                                                 | When                                                                                                                       |
| --------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| hallmark                                                                                                              | A brand-new standalone page only. Do not combine with impeccable. Its CSS stamp rule conflicts with al-folio's SCSS layout |
| security-audit                                                                                                        | Scoped review of `.github/workflows`, Gemfile and npm deps. 22 KB skill; full workflow is overkill for a static site       |
| git-guardrails-claude-code                                                                                            | Matches your "do not push automatically" rule; it edits hooks config, so ask first                                         |
| prototype, to-spec, wayfinder, triage, implement, implement-spec, retro, teach, wait-what, to-questionnaire, ask-matt | Larger software projects (IMPSY, PickNPlay), not site tweaks                                                               |
| codebase-design, improve-codebase-architecture, domain-modeling, tdd                                                  | Python/React research code with tests                                                                                      |
| gc-minimal-zine-poster, ip-as-logo                                                                                    | Posters or a mascot/favicon idea; not core                                                                                 |
| figma, slideshow                                                                                                      | See "Misnamed" below; slideshow only for HyperFrames decks                                                                 |

## Tier 3: not relevant now

| Skill                                                                                                                     | Why                                                                                                                                               |
| ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| design-taste-frontend                                                                                                     | Built for company marketing sites; conflicts with academic layout; Stop hook runs on every turn while loaded                                      |
| migrate-to-shoehorn, scaffold-exercises, setup-pre-commit, setup-matt-pocock-skills                                       | TypeScript test migration, course scaffolding, Husky setup (repo already has `.pre-commit-config.yaml` and Prettier), per-repo Matt Pocock config |
| hyperframes, hyperframes-cli, hyperframes-registry, media-use, remotion-to-hyperframes, reverse-any-video, style-sampling | Video authoring. The NIME 2026 video deadline (30 Apr 2026) has passed; revisit only for project demo clips                                       |
| voicestudio                                                                                                               | Needs a local VoiceStudio server; no website use                                                                                                  |
| agent-desktop, agent-desktop-macos                                                                                        | Overlaps the built-in computer-use tool; needs a separate CLI and macOS permissions                                                               |
| wizard                                                                                                                    | Interactive bash walkthroughs for infra setup                                                                                                     |

## Problems found

1. **Misnamed:** `figma` is a HyperFrames skill ("bring Figma into a video"), not a Figma design skill. Its name can mislead routing against your Figma MCP. Rename or disable.
2. **Context cost:** all 51 descriptions load into every session. About 30 are Tier 3 or niche. Moving them to a disabled folder (for example `~/.claude/skills-disabled/`) reduces noise and mis-triggering. Not done automatically (your rule: no automatic deletes).
3. **Overlap:** impeccable, hallmark and design-taste-frontend all claim "build/design a website". Routing is set in `site-revision` section 1.
4. **Secret exposure:** `~/.claude/settings.json` holds a Tavily API key in plain text. Rotate it and move it to an environment variable.
5. **Untested:** none of the skills has been run end to end. Validate impeccable on one page before relying on it.

## Suggested prune list (needs your yes)

Disable: hyperframes, hyperframes-cli, hyperframes-registry, media-use, remotion-to-hyperframes, reverse-any-video, style-sampling, slideshow, figma, voicestudio, agent-desktop, agent-desktop-macos, design-taste-frontend, migrate-to-shoehorn, scaffold-exercises, setup-pre-commit, setup-matt-pocock-skills, wizard.
