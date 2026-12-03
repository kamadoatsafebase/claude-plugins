# claude-plugins

A personal [Claude Code](https://docs.claude.com/claude-code) plugin marketplace: skills, an agent, and hooks for commit/ticket hygiene, knowledge management, and general dev productivity.

## Installing

This repo is a plugin marketplace (`.claude-plugin/marketplace.json`, owner `personal`). Add it and install plugins:

```
/plugin marketplace add kamadorueda/claude-plugins
/plugin install approval-queue
/plugin install harness
/plugin install knowledge-base
/plugin install utilities
```

## Structure

Each top-level directory is a plugin with its own `.claude-plugin/plugin.json`:

```
<plugin>/
├── .claude-plugin/plugin.json
├── skills/<name>/SKILL.md   # slash-command skills (plus optional references/)
├── agents/<name>.md         # subagent definitions (utilities only)
├── hooks/                   # hook scripts + hooks.json (harness only)
└── scripts/                 # helper CLIs (knowledge-base only)
```

## Plugins

### approval-queue

A private [Forky](https://forky.drata.net/) page that lists your open, non-draft PRs. PRs that are ready for review are grouped by Linear project. PRs with a merge conflict or requested changes go in a separate "Needs attention" section and are not selected by default. Each PR has a GitHub link, a Linear review link, and a checkbox. Each project has a checkbox that selects or clears all its PRs, and an "Approve all" button that copies the approve command for just that project. A filter box (press `/`) narrows the list, and Select all and Clear act on the PRs that match. A bar at the bottom keeps the selected count and the Copy button in reach while you scroll. The page builds a Slack message ("10 PRs need your approval: <link>") and an approve command that runs every approval at once with `xargs`, in bash or zsh. It reads `data.json` every 30 seconds and shows a "Last updated … ago" counter that ticks every second. `/data.json` always returns 200 with all the data: every PR (with its Linear project slug), `ready` and `needsAttention` counts, and a `projects` list that groups PR URLs by project slug, so a script can auto-approve projects on an allowlist.

- **/approval-queue:refresh** — gets PRs with merge and review state (`scripts/fetch-github`), looks up the Linear project of new tickets and caches it (`scripts/remember-projects`), gets Linear review links with the Linear MCP `list_diffs` tool, builds the site (`scripts/build-page`), and uploads it to Forky (`scripts/publish`). State lives in `~/.claude/approval-queue/`. Needs WARP. Run it on a loop to keep the page fresh: `/loop 5m /approval-queue:refresh`.
- **Data contract** — `skills/refresh/references/data.schema.json` (JSON Schema 2020-12) defines `data.json`. `scripts/build-data` builds it, and `scripts/validate-data` checks it against the schema and checks that the counts and project groups match the PR list. A build that fails the check is never uploaded. The page's "Use this data" section documents the files for people who consume them.
- **Tests** — `scripts/test` builds the site from the fixtures in `tests/fixtures/` (mixed PR states, an empty queue, and an invalid file), and compares the output to `expected.json`. Needs `jq` and `uv`.

### harness

Always-on rules shaping how the main session works: delegate to subagents, and write every human-facing text in plain English.

- **SessionStart hook** — prints `session-start.txt` at session start. It carries two sections: *Orchestration Mode* (break requests into steps, delegate each via the Agent tool, parallelize independent steps, avoid pausing for clarification) and *Plain English Mode* (run `utilities:plain-english` over messages, commit messages, PR text, tickets, and docs, applying its rules directly for short replies).
- **UserPromptSubmit hook** (`hooks/user-prompt-submit.sh`) — reinjects both reminders on each main-session user prompt (skipped for subagents).

### knowledge-base

Manages long-lived "knowledge-base" projects (intent, context docs, implementation steps) on disk via the `kbctl` helper (`scripts/kbctl`, configured in `docs/config.md`, layout in `docs/structure.md`).

- **/elaborate `<project>`** — creates the KB project if new (`kbctl init`), reads its state, then collaborates with the user to define intent, target structure, future work, context docs, and numbered implementation steps.
- **/execute `<project>`** — runs the single next pending step (`kbctl next`) as written, blocking destructive commands (`rm -rf`, force-push, `DROP`/`TRUNCATE`, `terraform destroy`, etc.) pending user confirmation, then moves the step to `complete/` (`kbctl move`).
- **/list** — prints all KB projects with pending step counts and titles (`kbctl list`).

### utilities

Standalone developer-productivity skills, plus one agent.

- **/commit-and-ticket** — thin proxy invoking the `utilities:commit-and-ticket` agent to verify HEAD's commit message matches its diff and links a valid Linear ticket, regenerating the message and/or filing a ticket as needed.
- **commit-and-ticket agent** (`agents/commit-and-ticket.md`) — does the actual work: parses natural-language args (team, project, parent ticket, explicit ticket link, skip-ticket/skip-project), judges message accuracy against the diff, creates or links a Linear ticket (self-assigned, mandatory project or explicit opt-out), regenerates the message under commitlint-compatible rules, and amends HEAD.
- **/plain-english `[text|file|description]`** — rewrites text to read human, concise, and simple: removes AI writing patterns, then applies the generalizable subset of [ASD-STE100](https://www.asd-ste100.org/) Simplified Technical English. Both rule sets live in the skill's `references/`, so it needs no external plugin.
- **/decision-page `[description]`** — builds a private HTML artifact for decisions that need context: one section per decision with evidence, exact commands, and 2 to 4 option cards (one recommended). A sticky bar composes a one-line answer (`1: <option>. 2: <option>. Note: ...`) with a Copy button, and a "Send to Claude" button when the `comments` capability is available. The page template (Tailwind, light and dark themes) lives in the skill's `references/`.
- **/remove-merged-branches** — deletes local git branches with zero unique commits vs. `origin/main`, after listing them and confirming with the user.

## Notes / gaps

- `knowledge-base/docs/config.md` hardcodes `KB_ROOT=~/data/kb` — edit before using knowledge-base skills on a new setup.
- No repo-level `CLAUDE.md`. Orchestration and plain-English behavior come solely from the `harness` plugin's hooks.
- `/plain-english` keeps its rules in `references/`: `ai-patterns.md` (adapted from [blader/humanizer](https://github.com/blader/humanizer) v3.0.0, MIT) and `asd-ste100.md`. Re-sync the first by hand when upstream changes.
- The `harness` plugin's Plain English Mode expects the `utilities` plugin to be installed.
