---
name: refresh
description: Build or refresh the Approval Queue, a private Forky page that lists the user's open non-draft PRs grouped by Linear project, puts PRs with merge conflicts or requested changes in a separate section, and offers a Slack message and an xargs command that approves the selected PRs at once. Use when the user types /approval-queue:refresh, or runs it on a loop (for example /loop 5m /approval-queue:refresh).
---

# /approval-queue:refresh

Publish the user's open PRs to Forky at `https://<name>.forky.drata.net/`, and update the same app on each run. The page reads `data.json` every 30 seconds, so an open tab picks up each refresh without a reload.

State lives in `~/.claude/approval-queue/` (the state folder):

- `name`: the Forky app name.
- `gh.json`, `linear.json`: the inputs of the last run.
- `projects.json`: a cache from Linear ticket ID to its project's name, slug, ID and URL (`null` when the ticket has no project).
- `site/`: the files that are uploaded.

---

## Step 1 — Pick the app name

Run `mkdir -p ~/.claude/approval-queue`.

If `~/.claude/approval-queue/name` exists, use its content. If not, use `<github-login>-approval-queue`, where the login comes from `gh api user --jq .login`, in lowercase. Write that name to `~/.claude/approval-queue/name`.

## Step 2 — Get the PRs from GitHub

```
${CLAUDE_PLUGIN_ROOT}/scripts/fetch-github ~/.claude/approval-queue
```

It writes `gh.json` with each PR's merge and review state. It prints the Linear ticket IDs from PR titles that are not in `projects.json` yet, one per line. The output is empty when every ticket is known.

## Step 3 — Look up new Linear projects

Skip this step when Step 2 printed nothing.

For each printed ticket ID, call the Linear MCP tool `get_issue` with `id: "<ticket>"` and `fields: ["project", "projectId"]`. Load it with ToolSearch first if it is deferred. Make the calls in parallel.

Then, for each different `projectId`, call `get_project` with `query: "<projectId>"`. From its result take `name`, `id` (like `P-REL-3229`), `url`, and the slug, which is the last part of `url` (like `qnr-server-release-stabilization-332616afe5c1`).

Save the results in one call:

```
${CLAUDE_PLUGIN_ROOT}/scripts/remember-projects ~/.claude/approval-queue '{"REL-1": {"name": "…", "slug": "…", "id": "P-…", "url": "https://linear.app/…"}, "REL-2": null}'
```

Use `null` when the issue has no project or a lookup fails.

## Step 4 — Get the Linear review links

Call the Linear MCP tool `list_diffs` three times in parallel, with `author: "me"` and `limit: 100`: once each with `status: "open"`, `status: "inReview"`, and `status: "approved"`. Linear moves a PR to `inReview` as soon as anyone reviews it, and to `approved` after one approval, even when GitHub still needs more approvals, so `open` alone misses those PRs. For each call, if `hasNextPage` is true, call it again with the `cursor` until it is false.

Then call `get_diff` with `urlOrId: "<PR URL>"`, in parallel, for each PR URL in `~/.claude/approval-queue/gh.json` that no diff returned. Add each one that is found. Skip the ones that fail.

Write `~/.claude/approval-queue/linear.json` as a JSON array with one object per diff:

```json
[{ "url": "<diff.url>", "appUrl": "<diff.appUrl>" }]
```

If the Linear tool fails, write `[]` and continue. The page then shows the PRs without Linear review links.

## Step 5 — Build the site

```
${CLAUDE_PLUGIN_ROOT}/scripts/build-page ~/.claude/approval-queue
```

It writes these files to `site/`:

- `data.json`, built by `scripts/build-data` and checked by `scripts/validate-data` against `references/data.schema.json`. If the check fails, the script stops before it replaces the old `data.json`. Show the error and stop. Do not upload.
- `schema.json`, a copy of the schema.
- `index.html`, the page.

## Step 6 — Upload to Forky

```
${CLAUDE_PLUGIN_ROOT}/scripts/publish ~/.claude/approval-queue/site <name>
```

The first line of output is the HTTP status:

- **200**: done. A new app is private, so only the owner can open it. The script does not change access. To share it, use the `forky` skill's access flow.
- **302** or **000**: WARP is off. Tell the user to turn on WARP, and stop.
- **403**: someone else owns the name. Tell the user, and ask for a new name to write to `~/.claude/approval-queue/name`.
- Anything else: show the status and body, and stop.

## Step 7 — Report

Print one line: the number of PRs and `https://<name>.forky.drata.net/`. On a loop run, say nothing else.
