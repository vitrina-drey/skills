Quickstart:

```bash
npx skills add vitrina-drey/skills --skill=v-to-project-spec
```

```bash
npx skills update v-to-project-spec
```

[Source](https://github.com/vitrina-drey/skills/tree/main/skills/engineering/v-to-project-spec)

## What it does

`v-to-project-spec` turns the current conversation into a spec and publishes it as a GitHub issue that also lands on your **GitHub Project (V2)** board. Like `v-to-spec`, it does not interview you again — it synthesises what the conversation already settled; the only difference is altitude: the published issue joins the project board, where it can serve as the **parent spec** for a multi-repo breakdown.

## When to reach for it

You invoke this by typing `/v-to-project-spec` — the agent won't reach for it on its own.

Reach for it when the work you've been discussing belongs to a project tracked on a Projects (V2) board — typically several repos (backend, frontend, infra) under one owner. For a single-repo change with no board, use [v-to-spec](https://github.com/vitrina-drey/skills/tree/main/docs/engineering/v-to-spec.md).

## Prerequisites

A GitHub tracker configured by [setup-vitrina-skills](https://github.com/vitrina-drey/skills/tree/main/docs/engineering/setup-vitrina-skills.md), and a Projects (V2) board. The first run discovers the board from the Projects linked to the repo and records it in `docs/agents/project-v2.md`, which later runs — and `/v-to-project-tickets` — read. The `gh` token needs the `project` scope (`gh auth refresh -s project`).

## Same spec, project altitude

The spec itself is unchanged from `v-to-spec`: problem, solution, an extensive user-story list, implementation and testing decisions, with the testing **seams** sketched and confirmed with you before anything is written. What the board adds is a shared surface: the spec issue becomes the parent that [v-to-project-tickets](https://github.com/vitrina-drey/skills/tree/main/docs/engineering/v-to-project-tickets.md) later breaks into sub-issues routed across the project's repos, all visible in one place.

## Where it fits

It replaces [v-to-spec](https://github.com/vitrina-drey/skills/tree/main/docs/engineering/v-to-spec.md) as the chain step when the build is multi-repo on a Projects (V2) board:

```txt
v-grill-with-docs → v-to-project-spec → v-to-project-tickets → v-implement → v-code-review
```

When you're unsure which skill or flow fits, [v-ask-matt](https://github.com/vitrina-drey/skills/tree/main/docs/engineering/v-ask-matt.md) routes you.
