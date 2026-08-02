Quickstart:

```bash
npx skills add mattpocock/skills --skill=v-implement
```

```bash
npx skills update v-implement
```

[Source](https://github.com/mattpocock/skills/tree/main/skills/engineering/v-implement)

## What it does

`v-implement` builds the work described in a spec or a set of tickets — driving it through test-driven development, typechecking, and the full test suite, then handing off to review and committing to the current branch.

It does **not** decide what to build. The spec is already settled and the seams are already agreed; `v-implement` executes that plan rather than reopening it. It is the hands, not the head — the thinking happened upstream.

## When to reach for it

You invoke this by typing `/v-implement` — the agent won't reach for it on its own.

Reach for it once the work is written down as a spec or split into tickets and you're ready to turn that into code. If the spec doesn't exist yet, write it first — for that, use [v-to-spec](https://aihero.dev/skills-v-to-spec), or [v-to-tickets](https://aihero.dev/skills-v-to-tickets) to break a spec into tickets. If you just want to build something test-first without a full spec, drop to [v-tdd](https://aihero.dev/skills-v-tdd) directly.

## Pre-agreed seams

The idea `v-implement` runs on is the **seam** — the stable interface a feature is tested at, chosen before any code is written. It doesn't invent seams mid-build; it uses the ones already picked (during [v-to-spec](https://aihero.dev/skills-v-to-spec)) and writes tests against them via [v-tdd](https://aihero.dev/skills-v-tdd). Working at pre-agreed seams is what keeps the implementation honest: the tests target something durable, so the code underneath can move without the tests moving.

Around that core it keeps the loop tight — typecheck often, run single test files as it goes, run the whole suite once at the end — then closes out with a review pass and a commit to the current branch.

## Where it fits

`v-implement` is the build step near the end of the main chain, just before the review:

```txt
v-grill-with-docs → v-to-spec → v-to-tickets → v-implement → v-code-review
```

Reach for it after the work has been specced and sequenced, not before. Its key neighbours are [v-to-tickets](https://aihero.dev/skills-v-to-tickets), which produces the tickets — each declaring its blocking edges — that it works through, and [v-tdd](https://aihero.dev/skills-v-tdd), which it drives internally to write the tests at each seam before running its own [v-code-review](https://aihero.dev/skills-v-code-review) pass and committing. When you're unsure which skill or flow fits, [v-ask-matt](https://aihero.dev/skills-v-ask-matt) routes you.
