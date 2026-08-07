Quickstart:

```bash
npx skills add vitrina-drey/skills --skill=v-prototype
```

```bash
npx skills update v-prototype
```

[Source](https://github.com/vitrina-drey/skills/tree/main/skills/engineering/v-prototype)

## What it does

`v-prototype` builds a small, disposable program whose only job is to answer one design question — does this state model feel right, or what should this UI look like.

The code is **throwaway from day one**, and marked as such. It carries no tests, no error handling beyond what makes it run, no abstractions, and no persistence. The point is to learn something fast and then delete it — so the moment you start hardening it, you've stopped prototyping.

## When to reach for it

Type `/v-prototype`, or the agent reaches for it automatically when a task fits.

Reach for it when you have a design question that's hard to settle on paper — a state machine with cases you can't hold in your head, or a screen you can't picture until you see a few versions side by side. If instead something already built is misbehaving and you need to find out why, use [v-diagnosing-bugs](https://github.com/vitrina-drey/skills/tree/main/docs/engineering/v-diagnosing-bugs.md); prototyping explores what to build, not why the built thing is broken.

## Two branches

The question decides the shape, and there are two shapes:

- **"Does this logic / state model feel right?"** — a tiny interactive terminal app that pushes the state machine through the awkward cases, printing the full state after every action so you can watch what changes.
- **"What should this look like?"** — several radically different UI variations on one route, switchable from a floating bar, so you compare real renders instead of imagining them.

Picking the wrong branch wastes the whole prototype, so the question comes first. Both branches keep state in memory, run from one command, and surface the full state on every step.

## Keep the prototype as a primary source

A finished prototype leaves two things. The **answer** — the verdict plus the question it settled — is what you capture durably (a commit message, an ADR, an issue). The **prototype itself is a primary source** — the runnable evidence the answer came from.

The prototype doesn't belong in the main branch: no tests, no error handling, nothing to maintain. But that's not a reason to destroy it. Once the answer is captured, fold any validated decision into the real code, then capture the prototype on a throwaway branch — out of main, never merged — and leave a context pointer to it on the implementation issue. The main branch stays clean; the raw exploration stays one click away for anyone who wants to re-run it. A prototype left rotting in the main branch has outlived its purpose — a prototype captured as a primary source on a side branch hasn't.

## Where it fits

`v-prototype` is a reach-for-it-anytime standalone: you drop into it to resolve a design question, then drop back out. Its answer often feeds the next step — a validated state model or UI direction becomes settled input for [v-to-spec](https://github.com/vitrina-drey/skills/tree/main/docs/engineering/v-to-spec.md) to write up, or an architectural decision worth recording via [v-domain-modeling](https://github.com/vitrina-drey/skills/tree/main/docs/engineering/v-domain-modeling.md). When you're unsure which skill or flow fits, [v-ask-matt](https://github.com/vitrina-drey/skills/tree/main/docs/engineering/v-ask-matt.md) routes you.
