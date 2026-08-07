Quickstart:

```bash
npx skills add vitrina-drey/skills --skill=v-to-project-tickets
```

```bash
npx skills update v-to-project-tickets
```

[Source](https://github.com/vitrina-drey/skills/tree/main/skills/engineering/v-to-project-tickets)

## What it does

`v-to-project-tickets` breaks a **project spec issue** — the one `/v-to-project-spec` published to your GitHub Project (V2) board — into a set of tracer-bullet tickets. Each ticket is created as a **sub-issue** of the spec, in its **home repo** — the one repo whose code it changes — so in a project spanning a backend and a frontend repo, a frontend ticket lands in the frontend repo. Blocking edges between tickets become native GitHub blocked-by relationships, and every sub-issue joins the board.

## When to reach for it

You invoke this by typing `/v-to-project-tickets` — the agent won't reach for it on its own.

Reach for it once a project spec is published on the board and you want it split into agent-grabbable tickets across the project's repos. For a single-repo breakdown — local files or a tracker without a board — use [v-to-tickets](https://github.com/vitrina-drey/skills/tree/main/docs/engineering/v-to-tickets.md).

## Prerequisites

GitHub only: it needs the `gh` CLI with the `project` token scope, the board reference in `docs/agents/project-v2.md` (written by [v-to-project-spec](https://github.com/vitrina-drey/skills/tree/main/docs/engineering/v-to-project-spec.md)), and a published spec issue to break down. All the project's repos must live under the same owner — GitHub's cross-repo sub-issues don't span owners.

## Home repos and boundary splits

The skill first maps which repos the project spans — from the board's items, the spec's body, and you — and learns each repo's layer and vocabulary well enough to route tickets. Every ticket is still a **tracer bullet**, a vertical slice demoable on its own; when a slice would cross repo boundaries (a backend endpoint plus the frontend screen that consumes it), it splits at the boundary into one ticket per repo, the consumer blocked by the provider, each half still verifiable alone.

## Native edges, machine-readable frontier

Parent and blockers aren't just prose: each sub-issue is linked to the spec with GitHub's native sub-issue relationship, and to its blockers with native blocked-by relationships. That makes the **frontier** — tickets whose blockers are all done — machine-readable, so implementing agents can grab safe tickets from the board without parsing issue bodies. Labels respect each home repo's own triage vocabulary.

## Where it fits

The ticket step of the multi-repo chain:

```txt
v-grill-with-docs → v-to-project-spec → v-to-project-tickets → v-implement → v-code-review
```

It sits between [v-to-project-spec](https://github.com/vitrina-drey/skills/tree/main/docs/engineering/v-to-project-spec.md), which hands it the parent spec on the board, and [v-implement](https://github.com/vitrina-drey/skills/tree/main/docs/engineering/v-implement.md), run per ticket from each ticket's own repo. When you're unsure which skill or flow fits, [v-ask-matt](https://github.com/vitrina-drey/skills/tree/main/docs/engineering/v-ask-matt.md) routes you.
