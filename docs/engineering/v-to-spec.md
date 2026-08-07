Quickstart:

```bash
npx skills add vitrina-drey/skills --skill=v-to-spec
```

```bash
npx skills update v-to-spec
```

[Source](https://github.com/vitrina-drey/skills/tree/main/skills/engineering/v-to-spec)

## What it does

`v-to-spec` turns the current conversation and your codebase understanding into a spec (you may know this document as a PRD), then publishes it to your issue tracker.

It does **not** interview you again. By the time you reach for it, the alignment work is done — `v-to-spec` synthesises what is already known rather than asking a fresh round of questions.

## When to reach for it

You invoke this by typing `/v-to-spec` — the agent won't reach for it on its own.

Reach for it once a change has been talked through and the domain language is settled, and you want that shared understanding written down before any code is written. If you *haven't* aligned yet, grill first — for that, use [v-grill-with-docs](https://github.com/vitrina-drey/skills/tree/main/docs/engineering/v-grill-with-docs.md). To split the finished spec into tickets, use [v-to-tickets](https://github.com/vitrina-drey/skills/tree/main/docs/engineering/v-to-tickets.md).

## Prerequisites

`v-to-spec` publishes into your issue tracker, so [setup-vitrina-skills](https://github.com/vitrina-drey/skills/tree/main/docs/engineering/setup-vitrina-skills.md) must have configured the tracker and triage labels for this repo first. It applies the `ready-for-agent` label itself — no separate triage pass needed.

## What the spec includes

- **Problem statement** — what is broken or missing, and why it's worth solving, in the project's own vocabulary.
- **Solution** — the shape of the fix at a high level, before any implementation detail.
- **User stories** — an extensive, numbered list of the concrete behaviours the change must support, each one independently checkable.
- **Implementation decisions** — the choices already settled during the conversation, so they aren't relitigated later.
- **Testing decisions** — the seams the feature will be tested at, and what "done" looks like.
- **Out-of-scope items** — what this change deliberately does *not* cover, to keep the ticket bounded.
- **Further notes** — anything else worth carrying forward that doesn't fit the sections above.

## Deep modules

Before writing the spec, `v-to-spec` sketches the **seams** at which the feature will be tested and looks for **deep module** opportunities — a lot of functionality hidden behind a small, stable interface. It prefers existing seams to new ones and the highest seam possible, ideally just one across the whole change.

That matters for agentic development: a good interface gives tests something durable to target, so the code underneath can change without the tests moving.

## It's working if

- It starts writing the spec instead of asking you a fresh round of questions.
- It checks the seams with you before writing, and proposes as few as possible.
- The spec comes back in your project's domain vocabulary, not generic boilerplate.

## Where it fits

`v-to-spec` is a step in the main build chain:

```txt
v-grill-with-docs → v-to-spec → v-to-tickets → v-implement → v-code-review
```

Reach for it after the plan and domain language are resolved, and before you break the work into implementation tickets. Its key neighbours are [v-grill-with-docs](https://github.com/vitrina-drey/skills/tree/main/docs/engineering/v-grill-with-docs.md), which sharpens the context so the spec is precise, and [v-to-tickets](https://github.com/vitrina-drey/skills/tree/main/docs/engineering/v-to-tickets.md), which turns the spec into a set of tickets for [v-implement](https://github.com/vitrina-drey/skills/tree/main/docs/engineering/v-implement.md) to build. When you're unsure which skill or flow fits, [v-ask-matt](https://github.com/vitrina-drey/skills/tree/main/docs/engineering/v-ask-matt.md) routes you.
