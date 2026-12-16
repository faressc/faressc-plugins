---
name: feature-status
description: "Report where a feature stands, in two parts: progress (sub-issues merged, the state of each open one with its review round and CI, the parent PR with its checks and the sub-PRs still to merge into it, the decisions waiting for the user, the agents at work) and review (`:Review` commands per merged sub-PR, follow-up ranges, open sub-PRs, review in chain order with the riskiest rows marked). Read-only. Use when the user asks for the feature's status, what the state is, where they are, what they can review, how far an /implement run got, or what is merged, open or still running on a feature branch."
argument-hint: "[parent issue, sub-issue or feature branch, optional]"
---

# Feature status

Where a feature stands, during or after an `/implement` run. Every fact is read now from GitHub or git; nothing is guessed or carried over from earlier turns. **Read-only**: no merges, pushes, edits to issues, PRs or the ledger, no agents or runs started. A ledger that lags behind GitHub is reported, not fixed.

Before anything else, call the Skill tool with "pr-flow" (Claude Code lists it as "faressc-llm-plugin:pr-flow"). It defines what this skill reads: the repo facts (MCP server, default branch), the `Feature branch:` comment, a sub-PR body's first line, the ledger, and the review commands.

## Gather

1. **Feature**: from the argument (a parent issue, a sub-issue, a feature branch), else the issue this session's `/implement` run was given, else the current branch (`feat/<slug>-<n>` belongs to `feat/<slug>`). An issue leads to its parent (`issue_read`, `get_parent`), or is the parent when it has sub-issues; a branch leads to its big PR, whose first line names the parent. Ask when nothing leads anywhere.
2. **Parent**: the newest `Feature branch:` comment (`get_comments`), and the sub-issues in order with their state (`get_sub_issues`).
3. **Big PR** (the report calls it the parent PR): `list_pull_requests` with `head` `<owner>:<feature branch>`, `state: "all"`. Its body is the ledger.
4. **Sub-PRs**: `list_pull_requests` with `base` the feature branch, `state: "all"`, plus open PRs whose head is a `feat/<slug>-<n>` branch based on another sub-PR's branch. Each merged one's merge commit is its `merge_commit_sha` (`pull_request_read`, `get`); each open one's review rounds and carried fixes come from its body, reviews and comments.
5. **Git**: `git fetch origin`, then `git log --first-parent --format='%h %s' origin/<default>..origin/<feature branch>`. First-parent commits that are not sub-PR merge commits are the follow-up commits.
6. **CI**: for the feature branch and every open sub-PR branch, the runs of its head SHA (`actions_list`: `list_workflow_runs` filtered by branch, then `list_workflow_jobs`), per workflow: jobs green, running, failing (name the failing ones), or no run.
7. **Running work**: this session's background agents and tasks (`ListAgents`, the task list) that work on the feature, one of its sub-issues or sub-PR branches.

## Report: progress first, then review

````markdown
## Where we are

**2 of 4 sub-issues merged** into `feat/presets` (head `783794b`); the next merge is #47 as soon as its two macOS jobs are green.

| Ticket | Sub-PR | State |
|---|---|---|
| #43 Factory presets | #47 | review round 2 done, its findings fixed; build_test 17 of 19 green, 2 running (macOS runners queued); carries the browser's sort fix |
| #44 Preset export | none | being implemented |

**Parent PR #48** (`feat/presets` → `main`): https://github.com/<owner>/<repo>/pull/48
- Checks on `783794b`: green: build_test, lint; running: mobile (ios-sim, android-arm64); failing: none
- Still to merge into it: #47, then #44's sub-PR; then its runs on the final state are the gate.

Decisions for you:
- #42: the browser reloads the whole list on every change; keep it or diff the list?

Running:
- `impl-43`: waits for #47's macOS jobs, then merges it
- `impl-44`: implements #44, tests written, build running

## For review

```sh
git fetch origin && git switch feat/presets && git merge --ff-only origin/feat/presets
```

- every sub-PR as one entry: `:DiffviewFileHistory --range=origin/main..HEAD --first-parent --diff-merges=first-parent --reverse`
- the whole feature: `:Review origin/main...origin/feat/presets`

| Ticket | Sub-PR | Command | Focus |
|---|---|---|---|
| #41 Save and restore a preset | #45 | `:Review 15372c8^1..15372c8` | |
| #42 Preset browser | #46 | `:Review 51da992^1..51da992` | **most time:** change notifications cross from the loader thread to the UI |

**Follow-up commits**
- `:Review 51da992..783794b` CI fixes: a missing include on macOS, the browser test ordered instead of timed

**Open sub-PRs**
- #47 `:Review origin/feat/presets...origin/feat/presets-43`

Review in the table's order (the DiffviewFileHistory entry walks them oldest first); `/explain-pr <number>` for a walkthrough. Each `:Review` checks out its right end, detached; back to the branch afterwards: `git switch feat/presets`.
````

- **Progress**: the merged sub-issues are only counted in the first line. The table has one row per sub-issue not merged, in chain order. Its State is a short phrase of concrete facts: review round done or running, fix round in progress, CI per workflow on its head, what it waits for (runners, a fix, the user), notable fixes it carries; without a sub-PR, "being implemented" or "not started". Right after the table, the big PR as its own **Parent PR** block: number, direction (`<feature branch>` → `<default>`) and URL; its checks on the feature branch's head per workflow, green / running / failing, with the running and failing jobs named; the sub-PRs still to merge into it, in order. Wherever the report shows it to the user it is the parent PR, never the big PR. Decisions are the ledger's "Open review notes" that ask the user, one line each. Running work is one line per agent or task.
- **Review**: the repo's default branch in place of `main`, real names and SHAs. The merged table in merge order, which is also the review order: each sub-PR builds on the ones before it. Its Focus column is empty except on the rows of the sub-PRs that carry the most risk (shared or real-time code, public API, open review notes, follow-up fixes naming them), at most three, which read `**most time:** <reason in a few words>`. Follow-up commits as one `<before>..<after>` range per unbroken run of them, with one line saying what the range is about overall, not one line per commit. Open sub-PRs three-dot against the branch each builds on (its `base`). Every command is pr-flow's `:Review` form, never `:DiffviewOpen` with a commit range (no language server on either side). Under them, only the line on the review order, `/explain-pr` and the way back to the branch.
