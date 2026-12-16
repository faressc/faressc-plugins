# Engineering

Daily code work.

## User-invoked

Reachable only when you type them (`disable-model-invocation: true`).

- **[grill-with-docs](./grill-with-docs/SKILL.md)**: the `grill-me` interview, which also writes the glossary and ADRs as it goes. Hands off to `grilling` and `domain-modeling`.
- **[triage](./triage/SKILL.md)**: move issues and outside pull requests you did not plan through the triage states: check the claim against the code, grill if needed, then label it and post an agent brief, questions for the reporter, or the reason it is closed. Rejected features are recorded under `.out-of-scope/`.
- **[to-tickets](./to-tickets/SKILL.md)**: break a plan into GitHub issues in order, a parent issue and its sub-issues, published once you approved the split.
- **[implement](./implement/SKILL.md)**: implement a feature's issues in order, up to and including the one you name, each as a reviewed and merged sub-PR into the feature branch; or one standalone issue as a draft PR. Follows `pr-flow`, reviews with `issue-review`, takes bugs through `diagnosing-bugs`.
- **[explain-pr](./explain-pr/SKILL.md)**: explain what the current branch or PR changes, in plain language and in execution order, with code references.
- **[retro](./retro/SKILL.md)**: a retrospective on a coding session: candidates for improving the agent's environment (navigation, automated checks, coding standards, steering files), presented to you; it edits nothing by itself.

## Model-invoked

Model- or user-reachable (rich trigger phrasing so the model can reach for them).

- **[pr-flow](./pr-flow/SKILL.md)**: the rules for issue and pull-request work: feature branch, sub-PRs, the big PR and its ledger, commits, tests, the CI decision, what an agent may merge, and the glossary and ADRs to read first. Repo facts come from the "Agent workflow" section of the repo's `AGENTS.md`.
- **[issue-review](./issue-review/SKILL.md)**: review one pull request against its base in two parallel sub-agents, one for the repo's standards (and missing tests), one for the issue it implements; the two reports stay separate.
- **[feature-status](./feature-status/SKILL.md)**: where a feature stands, during or after an `/implement` run, in two parts: progress (how many sub-issues are merged, a table of the open ones with their review round and CI, the parent PR with its checks and the sub-PRs still to merge into it, the decisions waiting for you, the agents at work) and review (the `:Review` commands per merged sub-PR, follow-up ranges with one summary each, the open sub-PRs, review in chain order with the riskiest rows marked in the table). Read from GitHub and git; it changes nothing.
- **[diagnosing-bugs](./diagnosing-bugs/SKILL.md)**: diagnosis loop for hard bugs and performance regressions: no fix before one command reproduces the bug.
- **[domain-modeling](./domain-modeling/SKILL.md)**: build and sharpen the project's domain model: challenge terms, and write `GLOSSARY.md` and ADRs (`docs/adr/`) the moment a term or a decision is settled.

The flow: `/triage` for an issue that came in, or `/grill-me` or `/grill-with-docs` for a plan, then `/to-tickets`, then `/implement <issue number>`, ask for the feature's status (`/feature-status`) during or after the run, then review on the feature branch with `/explain-pr <sub-PR number>`, and `/retro` after a run; `/next-up` (productivity bucket) says what comes after.

All of these except `explain-pr`, `implement`, `pr-flow` and `feature-status` come from [mattpocock/skills](https://github.com/mattpocock/skills) (MIT, commit `d6539114`); each keeps the upstream `LICENSE` beside its `SKILL.md`. `diagnosing-bugs` and `domain-modeling` are unchanged; `grill-with-docs` only adds the plugin-namespaced skill names; `triage`, `to-tickets`, `issue-review` (upstream `code-review`) and `retro` are adapted, the changes are listed in the repo's `AGENTS.md`. None of the skills here calls `gh`.
