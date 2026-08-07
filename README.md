# Engineering Skills

Agent skills (slash commands and behaviours) for Claude Code and Codex, covering our engineering workflow — grilling, spec/ticket flows, TDD, code review, domain modelling, and more. Internal repo: see [CLAUDE.md](./CLAUDE.md) for how the repo itself is organized and maintained.

## Installation

1. Clone this repo.
2. Run `scripts/link-skills.sh`. It symlinks every skill into `~/.claude/skills` (Claude Code) and `~/.agents/skills` (Codex and other Agent Skills-compatible harnesses), so a `git pull` keeps installed skills current. Re-run it after pulling changes that add, remove, or rename a skill.
3. In a repo where you'll use these skills, run `/setup-vitrina-skills` once. It will:
   - Ask you which issue tracker you want to use (GitHub, Linear, or local files)
   - Ask you what labels you apply to tickets when you triage them (`/v-triage` uses labels)
   - Ask you where you want to save any docs we create

Not sure which skill or flow fits your situation? Run `/v-ask-matt` — it routes you to the right one.

## Reference

These split on one axis — who can invoke them. **User-invoked** skills are reachable only when you type them (e.g. `/v-grill-me`); their job is to orchestrate. **Model-invoked** skills can be invoked by you _or_ reached for automatically by the agent when the task fits; they hold the reusable discipline. A user-invoked skill may invoke model-invoked skills, but never another user-invoked one.

### Engineering

Skills for daily code work.

**User-invoked**

- **[v-ask-matt](./skills/engineering/v-ask-matt/SKILL.md)** — Ask which skill or flow fits your situation. A router over the user-invoked skills in this repo.
- **[v-grill-with-docs](./skills/engineering/v-grill-with-docs/SKILL.md)** — Grilling session that also builds your project's domain model, sharpening terminology and updating `CONTEXT.md` and ADRs inline.
- **[v-triage](./skills/engineering/v-triage/SKILL.md)** — Move issues through a state machine of triage roles.
- **[v-improve-codebase-architecture](./skills/engineering/v-improve-codebase-architecture/SKILL.md)** — Scan a codebase for deepening opportunities, present them as a visual HTML report, then grill through whichever one you pick.
- **[setup-vitrina-skills](./skills/engineering/setup-vitrina-skills/SKILL.md)** — Configure this repo for the engineering skills (issue tracker, triage labels, domain doc layout). Run once per repo before using the other engineering skills.
- **[v-to-spec](./skills/engineering/v-to-spec/SKILL.md)** — Turn the current conversation into a spec and publish it to the issue tracker. No interview — just synthesizes what you've already discussed.
- **[v-to-tickets](./skills/engineering/v-to-tickets/SKILL.md)** — Break any plan, spec, or conversation into a set of tracer-bullet tickets, each declaring its blocking edges — written as text in a local file, or as native blocking links on a real tracker.
- **[v-to-project-spec](./skills/engineering/v-to-project-spec/SKILL.md)** — Like `v-to-spec`, but for multi-repo projects: publishes the spec issue and adds it to the configured GitHub Project (V2) board.
- **[v-to-project-tickets](./skills/engineering/v-to-project-tickets/SKILL.md)** — Break a project spec issue into tracer-bullet sub-issues routed to each ticket's home repo across the project's repos, linked natively to the parent spec and added to the Project (V2) board.
- **[v-implement](./skills/engineering/v-implement/SKILL.md)** — Build the work described by a spec or set of tickets, driving `/v-tdd` at pre-agreed seams and closing out with `/v-code-review` before committing.
- **[v-wayfinder](./skills/engineering/v-wayfinder/SKILL.md)** — Plan a huge chunk of work, more than one agent session can hold, as a shared map of investigation tickets on the issue tracker — resolve them one at a time until the way to the destination is clear.

**Model-invoked**

- **[v-prototype](./skills/engineering/v-prototype/SKILL.md)** — Build a throwaway prototype to answer a design question — a runnable terminal app for state/logic questions, or several radically different UI variations toggleable from one route.
- **[v-diagnosing-bugs](./skills/engineering/v-diagnosing-bugs/SKILL.md)** — Disciplined diagnosis loop for hard bugs and performance regressions: reproduce → minimise → hypothesise → instrument → fix → regression-test.
- **[v-research](./skills/engineering/v-research/SKILL.md)** — Investigate a question against high-trust primary sources and capture the findings as a cited Markdown file in the repo, run as a background agent.
- **[v-tdd](./skills/engineering/v-tdd/SKILL.md)** — Test-driven development with a red-green-refactor loop. Builds features or fixes bugs one vertical slice at a time.
- **[v-domain-modeling](./skills/engineering/v-domain-modeling/SKILL.md)** — Actively build and sharpen a project's domain model — challenge terms against the glossary, stress-test with edge-case scenarios, and update `CONTEXT.md` and ADRs inline.
- **[v-codebase-design](./skills/engineering/v-codebase-design/SKILL.md)** — Shared discipline and vocabulary for designing deep modules: a lot of behaviour behind a small interface, placed at a clean seam, testable through that interface.
- **[v-code-review](./skills/engineering/v-code-review/SKILL.md)** — Two-axis review of the diff since a fixed point: **Standards** (does it follow the repo's coding standards, plus a Fowler smell baseline?) and **Spec** (does it faithfully implement the originating issue/PRD?), run as parallel sub-agents so neither pollutes the other.
- **[v-resolving-merge-conflicts](./skills/engineering/v-resolving-merge-conflicts/SKILL.md)** — Work through an in-progress git merge or rebase conflict hunk by hunk, resolving by intent traced to each side's primary source, then finish the operation — never `--abort`.

### Productivity

General workflow tools, not code-specific.

**User-invoked**

- **[v-grill-me](./skills/productivity/v-grill-me/SKILL.md)** — Get relentlessly interviewed about a plan or design until every branch of the decision tree is resolved.
- **[v-handoff](./skills/productivity/v-handoff/SKILL.md)** — Compact the current conversation into a handoff document so another agent can continue the work.
- **[v-teach](./skills/productivity/v-teach/SKILL.md)** — Teach the user a new skill or concept over multiple sessions, using the current directory as a stateful teaching workspace.
- **[v-writing-great-skills](./skills/productivity/v-writing-great-skills/SKILL.md)** — Reference for writing and editing skills well: the vocabulary and principles that make a skill predictable.

**Model-invoked**

- **[v-grilling](./skills/productivity/v-grilling/SKILL.md)** — Interview the user relentlessly about a plan, decision, or idea until every branch of the decision tree is resolved. The reusable loop behind `v-grill-me` and `v-grill-with-docs`.

---

Forked from [mattpocock/skills](https://github.com/mattpocock/skills) by Matt Pocock, adapted for Vitrina's engineering workflow.
