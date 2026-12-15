---
name: current-state
description: "Report where a feature stands: merged sub-PRs with their review commands, follow-up commits, open sub-PRs and their CI, running agents and runs, the next merge and the decisions waiting for the user. Read-only. Use when the user asks what the state is, what they can review, how far an /implement run got, or what is merged, open or still running on a feature branch."
argument-hint: "[parent issue, sub-issue or feature branch, optional]"
---

# Current state

Where a feature stands, during or after an `/implement` run. Every fact is read now from GitHub or git; nothing is guessed or carried over from earlier turns. **Read-only**: no merges, pushes, edits to issues, PRs or the ledger, no agents or runs started. A ledger that lags behind GitHub is reported, not fixed.

Before anything else, call the Skill tool with "pr-flow" (Claude Code lists it as "faressc-llm-plugin:pr-flow"). It defines what this skill reads: the repo facts (MCP server, default branch), the `Feature branch:` comment, a sub-PR body's first line, the ledger, and the review commands.

## Gather

1. **Feature**: from the argument (a parent issue, a sub-issue, a feature branch), else the issue this session's `/implement` run was given, else the current branch (`feat/<slug>-<n>` belongs to `feat/<slug>`). An issue leads to its parent (`issue_read`, `get_parent`), or is the parent when it has sub-issues; a branch leads to its big PR, whose first line names the parent. Ask when nothing leads anywhere.
2. **Parent**: the newest `Feature branch:` comment (`get_comments`), and the sub-issues in order with their state (`get_sub_issues`).
3. **Big PR**: `list_pull_requests` with `head` `<owner>:<feature branch>`, `state: "all"`. Its body is the ledger.
4. **Sub-PRs**: `list_pull_requests` with `base` the feature branch, `state: "all"`, plus open PRs whose head is a `feat/<slug>-<n>` branch based on another sub-PR's branch. Each merged one's merge commit is its `merge_commit_sha` (`pull_request_read`, `get`).
5. **Git**: `git fetch origin`, then `git log --first-parent --format='%h %s' origin/<default>..origin/<feature branch>`. First-parent commits that are not sub-PR merge commits are the follow-up commits.
6. **CI**: `actions_list` (`list_workflow_runs`, filtered by branch) for the feature branch and every open sub-PR branch; the runs of the branch's head SHA give its state: running (any queued or in progress), failing (any failed: name the job), green (all succeeded), none.
7. **Running work**: this session's background agents and tasks (`ListAgents`, the task list) that work on the feature, one of its sub-issues or sub-PR branches.

## Report, in this order

````markdown
**2 of 4 sub-issues merged** into `feat/presets` (head `783794b`): saving, restoring and browsing presets.

```sh
git fetch origin && git switch feat/presets && git merge --ff-only origin/feat/presets
```

- every sub-PR as one entry: `:DiffviewFileHistory --range=origin/main..HEAD --first-parent --diff-merges=first-parent --reverse`
- the whole feature: `:DiffviewOpen origin/main...HEAD`

| Ticket | Sub-PR | Command |
|---|---|---|
| #41 Save and restore a preset | #45 | `:DiffviewOpen 15372c8^1..15372c8` |
| #42 Preset browser | #46 | `:DiffviewOpen 51da992^1..51da992` |

**Follow-up commits** `:DiffviewOpen 51da992..783794b`
- 783794b Fix CI: missing include on macOS (#41)

**Not merged**
- #43 Factory presets: sub-PR #47, review round 2 done, CI running; `:DiffviewOpen origin/feat/presets...origin/feat/presets-43`
- #44 Preset export: no sub-PR yet
````

Fill in the repo's default branch for `main` and the real names and SHAs. The table has one row per merged sub-PR, in merge order. Follow-up commits get one `<before>..<after>` range per unbroken run of them (usually one, at the tip), with a one-line summary per commit. An open sub-PR's review rounds come from its body or comments where they say so; its command is three-dot against the branch it builds on (its `base`).

Then, in prose, one short paragraph each:

- **Running**: each agent or task on the feature and what it is doing; CI runs in progress on the feature branch and the sub-PR branches.
- **Where we are**: the next merge in chain order and what it waits for (review, CI, a fix, the user); a failing run on the feature branch's head. Then the open decisions for the user, one line each: the ledger's "Open review notes" items that ask the user something.
- **Start reviewing with**: the two or three sub-PRs that carry the most risk (shared or real-time code, public API, open review notes, follow-up fixes naming them), each with the reason in a few words, and `/explain-pr <number>` for a walkthrough of one.
