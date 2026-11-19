# qa-engineer — Claude Code skill

Project-agnostic QA engineer skill: risk analysis → technique-based case list
(20-category catalogue) → run (parallel Sonnet subagents) → finding
verification → severity-ranked report + GO / NO-GO verdict. Every run
evaluates itself at the end (Phase 7) and is versioned with approved
proposals.

## Install

```bash
git clone git@github.com:unalcakir28/qa-engineer-skill.git ~/.claude/skills/qa-engineer
```

In Claude Code, `/qa-engineer` (or just saying "test this" is enough — the
skill triggers itself).

## Structure

- `SKILL.md` — the whole process as a short checklist (non-negotiables,
  kickoff, Phase 0–7, anti-patterns); each phase names the reference file it
  must read
- `references/` — the full text of each phase (`orient.md`, `case-list.md`,
  `execution.md`, `reporting.md`, `qa-memory.md`), the 20-category catalogue
  (`categories.md`), techniques, oracles, checklists, templates, test-data
  guide
- `CHANGELOG.md` — semver release history; each entry says which run's
  retrospective it came from
- `RETROSPECTIVES.md` — per-run self-evaluation log

Project-specific information does not go into this repo — it lives in each
project's own `.qa/` folder (see `references/qa-memory.md`).
