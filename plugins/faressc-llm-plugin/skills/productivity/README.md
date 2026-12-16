# Productivity

General workflow tools, not code-specific.

## User-invoked

Reachable only when you type them (`disable-model-invocation: true`).

- **[grill-me](./grill-me/SKILL.md)**: get relentlessly interviewed about a plan or design until every branch of the design tree is resolved. Hands off to `grilling`. `grill-with-docs` in the engineering bucket is the variant that also writes the glossary and ADRs as it goes.

## Model-invoked

Model- or user-reachable (rich trigger phrasing so the model can reach for them).

- **[grilling](./grilling/SKILL.md)**: interview the user relentlessly about a plan, decision, or idea, a round of numbered questions at a time, each with a recommended answer, until every branch of the design tree is resolved. The reusable interview primitive behind `grill-me`.
- **[next-up](./next-up/SKILL.md)**: what comes next on a project and who does it: the near-term steps in order, each yours or Claude's (a When / What / Whose table where runs or schedules give times), the later stages with their scope, exit and blockers, the side work, your decisions and what runs on its own, ending with one proposal of what Claude could start now. For software work and for ML training alike; read-only.

`grill-me` and `grilling` come from [mattpocock/skills](https://github.com/mattpocock/skills) (MIT, commit `d6539114`); each keeps the upstream `LICENSE` beside its `SKILL.md`. `next-up` is written here.
