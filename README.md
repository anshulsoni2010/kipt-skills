# Kipt skills

14 free, copy-ready Agent Skills for everyday engineering work. They work in Claude Code, Codex, Cursor and any agent that reads the open Agent Skills format.

## Install all of them

```bash
npx skills add https://github.com/anshulsoni2010/kipt-skills -a claude-code -a codex -g
```

Just one skill:

```bash
npx skills add https://github.com/anshulsoni2010/kipt-skills --skill code-review -a claude-code -g
```

Or copy one folder into `~/.claude/skills/` (Claude Code) or `~/.agents/skills/` (Codex).

## The skills

| Skill | What it does |
| --- | --- |
| [`code-review`](skills/code-review/SKILL.md) | Reviews a diff or pull request for bugs, edge cases, security issues and missing tests, and suggests the smallest fix for each. |
| [`commit-message`](skills/commit-message/SKILL.md) | Writes a commit message from the staged changes in the Conventional Commits style. |
| [`pr-description`](skills/pr-description/SKILL.md) | Writes a pull request title and description from the branch's commits and diff, with summary, changes, testing notes and risks. |
| [`release-notes`](skills/release-notes/SKILL.md) | Drafts release notes from pull requests merged since the last tag, grouped as Breaking, New, Improved and Fixed. |
| [`writing-style`](skills/writing-style/SKILL.md) | Applies the team's writing style to docs, READMEs, emails, announcements and UI text. |
| [`write-tests`](skills/write-tests/SKILL.md) | Writes unit tests for a function, module or change, following the project's existing test framework and patterns. |
| [`api-docs`](skills/api-docs/SKILL.md) | Writes reference documentation for REST API endpoints from the route handlers and types, with parameters, request and response examples, and errors. |
| [`bug-triage`](skills/bug-triage/SKILL.md) | Triages a bug report into a clear issue with steps to reproduce, expected and actual behavior, likely cause, severity and owner area. |
| [`db-migration`](skills/db-migration/SKILL.md) | Plans and reviews a database schema migration with a safety checklist covering locking, backfills, rollbacks and deploy order. |
| [`dependency-upgrade`](skills/dependency-upgrade/SKILL.md) | Upgrades a package or framework to a newer version by reading its changelog, finding affected code, making the changes and running the tests. |
| [`incident-postmortem`](skills/incident-postmortem/SKILL.md) | Writes a blameless incident postmortem from notes, timelines, logs and chat transcripts, with impact, root cause and action items. |
| [`codebase-tour`](skills/codebase-tour/SKILL.md) | Gives a guided tour of an unfamiliar codebase, covering what it does, how it is laid out, how a request flows through it, and how to run it. |
| [`accessibility-review`](skills/accessibility-review/SKILL.md) | Reviews UI code such as React, Vue or HTML components for accessibility problems against WCAG basics, with fixes. |
| [`meeting-notes`](skills/meeting-notes/SKILL.md) | Turns a meeting transcript or rough notes into short notes with decisions, action items with owners, and open questions. |

Each one is a starting point. Change the rules to fit your team; keep the folder name and `name` field in sync.

## Keep your own skills one keystroke away

These came from [Kipt](https://kipt.me), a keyboard-first library for your AI prompts and skills, stored as plain Markdown in your own GitHub. Turn any prompt into a skill with the free [SKILL.md generator](https://kipt.me/tools/skill-md-generator), and read the walkthrough for each skill in [14 Claude skills examples](https://kipt.me/guides/claude-skills-examples).

## License

MIT
