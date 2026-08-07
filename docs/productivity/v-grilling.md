Quickstart:

```bash
npx skills add vitrina-drey/skills --skill=v-grilling
```

```bash
npx skills update v-grilling
```

[Source](https://github.com/vitrina-drey/skills/tree/main/skills/productivity/v-grilling)

## What it does

`v-grilling` is the relentless interview that stress-tests a plan or design before you build it. It walks down the decision tree branch by branch, resolving the dependencies between decisions one at a time until you and the agent share the same understanding.

It asks **one question at a time** and waits for your answer before the next — never a bulk list, which is bewildering. Each question comes with the agent's own recommended answer, and any question the codebase can settle it explores instead of asking you. It won't start enacting the plan until you confirm the shared understanding has been reached.

## When to reach for it

Type `/v-grilling`, or the agent reaches for it automatically when a task fits — this is the underlying primitive, not a user-only entry point.

Reach for it when a plan or design still has soft spots and you want them surfaced before code is written. In practice you usually invoke it through one of its two wrappers rather than by name: for a plain grilling session use [v-grill-me](https://github.com/vitrina-drey/skills/tree/main/docs/productivity/v-grill-me.md); to have the session also write ADRs and a glossary as it goes, use [v-grill-with-docs](https://github.com/vitrina-drey/skills/tree/main/docs/engineering/v-grill-with-docs.md).

## The decision tree

The mental model is a **decision tree**: every plan branches into decisions, and decisions depend on each other. `v-grilling` descends that tree one node at a time, so an early answer can reshape which questions come next. That is why the questions arrive singly and in dependency order — a firehose of parallel questions loses the structure that makes the interview converge on a shared understanding.

## Pulled out on purpose

`v-grilling` is the **single source of truth** for the interview technique, split out as a model-invoked **primitive** so every skill that needs an interview can reach it instead of reinventing one. [v-grill-me](https://github.com/vitrina-drey/skills/tree/main/docs/productivity/v-grill-me.md) and [v-grill-with-docs](https://github.com/vitrina-drey/skills/tree/main/docs/engineering/v-grill-with-docs.md) are its two user-invoked front doors, but [v-improve-codebase-architecture](https://github.com/vitrina-drey/skills/tree/main/docs/engineering/v-improve-codebase-architecture.md) and [v-triage](https://github.com/vitrina-drey/skills/tree/main/docs/engineering/v-triage.md) also lean on it to pressure-test their own decisions.

Keeping the technique in one place means you can also reach for it directly when you just want the interview — without the ADR-writing or ticket-shaping that its wrappers add on top.

## Where it fits

`v-grilling` is the interview **primitive** under the main build chain: [v-grill-with-docs](https://github.com/vitrina-drey/skills/tree/main/docs/engineering/v-grill-with-docs.md) runs it to sharpen context before [v-to-spec](https://github.com/vitrina-drey/skills/tree/main/docs/engineering/v-to-spec.md) writes the spec. When you're unsure which entry point fits, [v-ask-matt](https://github.com/vitrina-drey/skills/tree/main/docs/engineering/v-ask-matt.md) routes you.
