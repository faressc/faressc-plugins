---
name: next-up
description: "Report what comes next on a project and who does it: the near-term steps in order, each the user's or Claude's (with times where a run or a schedule gives them), the later stages with their scope, exit and blockers, the side work, the decisions waiting for the user and what runs on its own, ending with one proposal of what Claude could start now. Read-only. Use when the user asks what's next, what is up next, what comes after this, the plan or roadmap from here, what they have to do or decide, or what runs while they are away; for software work (issues, PRs, releases, milestones) and for ML training (runs, screenings, confirmations, experiment series) alike."
argument-hint: "[project, milestone or experiment series, optional]"
---

# Next up

What comes next from here, and who does it. Every fact is read now: the plans, the notes kept on the project, GitHub, git, the runs, agents and checks at work. Nothing is guessed or carried over from earlier turns, and a time is given only where something gives it: a run's progress and rate, a schedule, a date the user set. **Read-only**: nothing is started, merged, pushed, filed or edited; the proposal at the end waits for the user's yes.

For one feature's progress and its review commands, `feature-status` is the deeper report; this one is wider and looks further ahead.

## Gather

1. **Scope**: from the argument, else the project of the working directory and this session's work. Ask when nothing leads anywhere.
2. **The plan**: the documents that order the work: plan and digest files, a design document's roadmap, milestones, a parent PR's ledger and checklists, an experiment plan. Then the notes the session keeps on the project's state (memory). Where two disagree, the newer wins and the report says so in a few words.
3. **Now**: what is in flight, read where it lives: open PRs with their checks, the open issues of the next milestone, release checklists; training runs and jobs with their step, rate and ETA, queue positions, the hosts they use; this session's agents, tasks and scheduled checks (`ListAgents`, the task list, crons and wake-ups). GitHub only through the MCP server of the repository's owner (`pr-flow` names it), never `gh`.
4. **Decisions**: every question waiting for the user: open review notes and questions in PRs and issues, choices a plan left open, results waiting for a listen or an accept, a release or a deploy only the user does.

## Report

Three parts, in this order: the near term by who acts, then further out, then the loose ends with one proposal. Software work reads like this:

````markdown
- You: review #48 and answer its three open questions.
  - Before the tag, because they change the public API:
    - the preset file's version field;
    - whether an import refuses unknown keys.
  - Can become issues: the browser's sort order, a cap on recent files.
- Me: prepare the tag on `feat/presets`.
  - Implement your decisions as follow-up commits, and file issues for the deferred ones.
  - The release commit: `[Unreleased]` → `[v1.4.0] - <date>`.
  - Pre-tag checks: the API diff against v1.3.0, the version lines.
- You: merge and tag.
  - Mark #48 ready and queue it; after the merge, tag v1.4.0 on main.
- Me: after the tag: close what the merge didn't close, bump the example app's pin.

**M5: cloud sync → v1.5**
- Scope: presets sync through the user's storage provider; conflicts resolved per field.
- Exit: two devices editing one preset converge in the integration test.
- New since the last report: the conflict rule moved here from M6.
- Process: a digest for your review first.

**M6: plugin hosts → v2.0**
- Blocker (your decision): a macOS runner with a display for the host tests.

**After M6**: unscheduled: #71 shared presets, #74 MIDI learn.

Should I start the M5 digest now, in parallel with your review of #48?
````

Training work reads like this, the near term as a table by horizon:

````markdown
This week, by horizon:

| When | What | Whose |
|---|---|---|
| today, by ~12:30 | E1 and E4 screening verdicts (15k steps against the new baseline) | mine: promote or close |
| today, ~14:00 | dataset release 0012 complete | yours: release it |
| this evening | the cross stage for what passed the screening | mine |
| tomorrow, from midday | E1/E4 possibly acceptable | yours: listen, accept |

After that, in this order:
1. E2 (smaller latents): right after your accept of E1, since it builds on E1's decoder. 100k steps, then a trade-off decision for you.
2. E3 (schedule variants): your choice between (a), (b) and (c); (b) could start right away.
3. E5: only if E1 doesn't remove the artifact.

On the side, without GPUs: the cluster checkout is pulled to main at the next drain.

Your next decisions:
- E3 ((b) is my recommendation).
- The release of 0012 once it's done.

Everything else runs on its own through the 20-minute check.
````

- **Near term**: the steps up to the next point where a stage closes (a release, a tag, an accept), in order. Each step starts with who acts, **You:** (the user) or **Me:** (Claude: this session or its agents), with its sub-steps nested and grouped by why they sit where they do ("Before the tag, because they change the public API"). When the steps hang on times (runs, schedules, ETAs), a When / What / Whose table instead, its Whose cell naming the action ("yours: release it"). A time comes from a run's rate or a schedule, marked `~` where it is an estimate; with nothing to give it, an order without times.
- **Further out**: each later stage under a bold heading naming it and where it leads ("M5: cloud sync → v1.5", "E2: smaller latents"), in order, with a few bullets: scope, exit (what makes it done), a blocker and whose decision it is, the process step it starts with, and **New since the last report:** for what changed. Training stages say what each waits for and the decision it ends in. One last block for what has no slot yet.
- **Side work**: what moves without blocking anything or using the scarce resource ("On the side, without GPUs").
- **Your decisions**: every open question for the user, one line each, the blocking ones first, with Claude's recommendation where it has one. In the software layout they sit inside the user's steps; in the training layout they get their own list.
- **Running on its own**: the agents, watchers and scheduled checks at work, in one line, so the user knows what needs nobody.
- **One proposal** to close: the next thing Claude could start now, in parallel with the user's part, as a question ("Should I start the M5 digest now, in parallel with your review of #48?"). Nothing is started before the yes.
- Real names throughout: issue and PR numbers, SHAs, run and job ids, file names. Leave out what the user already knows from the last report unless it changed.
