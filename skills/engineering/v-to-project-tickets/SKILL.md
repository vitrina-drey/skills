---
name: v-to-project-tickets
description: Break a project spec issue (published by v-to-project-spec) into a set of tracer-bullet sub-issues, each created in the repo it belongs to across the project's repos, linked to the parent spec and added to the GitHub Project (V2) board.
disable-model-invocation: true
---

# To Project Tickets

Break a **project spec issue** — the one `/v-to-project-spec` published to the Project (V2) — into a set of **tickets**: tracer-bullet vertical slices, each declaring the tickets that **block** it.

It differs from `v-to-tickets` in two ways:

- Tickets are not defaulted to the current repo's tracker. Each ticket is created as a **sub-issue of the parent spec issue**, in the repo it belongs to — which may be the current repo, a sibling repo, or several of each across the project (e.g. a backend repo and a frontend repo). A ticket about the frontend belongs in the frontend repo.
- Every sub-issue is also added to the **GitHub Project (V2)** board, so the whole breakdown appears alongside the spec.

The issue tracker and triage label vocabulary should have been provided to you — run `/setup-vitrina-skills` if not. This whole project-spec flow requires GitHub (it uses the `gh` CLI, native sub-issues, and Projects V2); if the configured tracker is anything else, say so and stop — `/v-to-tickets` covers single-repo breakdowns on other trackers, but it is not a substitute for this flow.

## Resolving the Project (V2)

Read `docs/agents/project-v2.md`, which records the project's **owner** (org or user) and **number** — `/v-to-project-spec` records it when it publishes the spec. If the file is missing, ask the user for the project (a URL like `https://github.com/orgs/<project-owner>/projects/<project-number>`, or an owner + number pair) and offer to record it in `docs/agents/project-v2.md` so future runs skip this step. If there's no published spec issue at all, stop and point the user at `/v-to-project-spec` first — this skill breaks an existing spec down; it can't start from nothing.

If `gh` commands touching Projects fail with a scope error, the user's `gh` token lacks the `project` scope — tell them to run `gh auth refresh -s project` and retry.

## Process

### 1. Find the parent spec issue

The parent is the spec issue `/v-to-project-spec` published. If the user passed a reference (an issue number or URL) as an argument, fetch it and read its full body and comments. Otherwise, look for it on the project board:

```
gh project item-list <project-number> --owner <project-owner> --format json --limit 1000
```

(The default limit is 30 — on a real board that silently hides items, so always pass `--limit`. Use `--jq` to trim the output to the fields you need: item title, repo, issue number/URL.)

Confirm with the user which item is the spec being broken down. Keep this output — step 2 reads from it too; don't re-fetch.

### 2. Discover the project's repos

Map out which repos the project spans:

- Collect the distinct repos of the board items from step 1's output.
- Check the parent spec's body for mentions of specific repos or modules.
- Confirm the candidate repo list with the user — they may add repos not yet on the board (e.g. a frontend repo with no issues yet).

Then understand each repo well enough to route tickets to it — skipping any repo you've already explored (the current repo usually is) and any whose role the spec or board already makes obvious. For a repo you do need to look at: if it's cloned locally (check sibling directories of the current repo), explore it directly; otherwise browse it remotely (`gh repo view <owner>/<repo>`, `gh api` for the file tree and key files like the README). You need to know what each repo is responsible for — its layer (backend, frontend, infra, shared library), its domain vocabulary, and any ADRs in the area you're touching. Ticket titles and descriptions should use the home repo's domain glossary vocabulary.

### 3. Draft vertical slices

Break the work into **tracer bullet** tickets, and give each ticket a **home repo** — the single repo whose code it changes.

Look for opportunities to **prefactor** — reshaping existing code so the implementation becomes easier. "Make the change easy, then make the easy change." A prefactor ticket is routed like any other: its home repo is the repo whose code it reshapes, and the tickets it eases are blocked by it.

<vertical-slice-rules>

- Each slice cuts a narrow but COMPLETE path through every layer (schema, API, UI, tests) — vertical, NOT a horizontal slice of one layer
- A completed slice is demoable or verifiable on its own
- Each slice is sized to fit in a single fresh context window
- Any prefactoring should be done first

</vertical-slice-rules>

**When a slice crosses repo boundaries, split it at the boundary.** A sub-issue lives in exactly one repo, so a tracer bullet that needs a backend endpoint and the frontend screen that consumes it becomes two tickets — one per repo — with the consumer blocked by the provider. Keep the split honest: each per-repo ticket must still be verifiable on its own (the provider ticket by exercising its interface; the consumer ticket against the now-real provider).

Give each ticket its **blocking edges** — the other tickets that must complete before it can start. A ticket with no blockers can start immediately. Blocking edges may cross repos.

**Wide refactors are the exception to vertical slicing.** A **wide refactor** is one mechanical change — rename a column, retype a shared symbol — whose **blast radius** fans across the whole codebase, so a single edit breaks thousands of call sites at once and no vertical slice can land green. Don't force it into a tracer bullet; sequence it as **expand–contract**. First expand: add the new form beside the old so nothing breaks. Then migrate the call sites over in batches sized by blast radius (per package, per directory), each batch its own ticket blocked by the expand, keeping CI green batch to batch because the old form still exists. Finally contract: delete the old form once no caller remains, in a ticket blocked by every migrate batch. Expand–contract tickets get home repos like any other: the expand and contract live in the repo that owns the changed form, and each migrate batch lives in the repo whose call sites it migrates — the old form staying live is exactly what lets each repo migrate independently. When even the batches can't stay green alone, keep the sequence but let the batches within each repo share an integration branch in that repo (branches don't span repos), all blocking a final integrate-and-verify ticket — green is promised only there.

### 4. Quiz the user

Present the proposed breakdown as a numbered list. For each ticket, show:

- **Title**: short descriptive name
- **Repo**: the home repo this sub-issue will be created in
- **Blocked by**: which other tickets (if any) must complete first
- **What it delivers**: the end-to-end behaviour this ticket makes work

Ask the user:

- Does the granularity feel right? (too coarse / too fine)
- Is each ticket routed to the right repo?
- Are the blocking edges correct — does each ticket only depend on tickets that genuinely gate it?
- Should any tickets be merged or split further?

Iterate until the user approves the breakdown.

### 5. Publish the sub-issues

First, fetch the parent spec's node ID once (it never changes): `gh issue view <issue-number> -R <owner>/<repo> --json id`.

Then publish one issue per ticket, in dependency order (blockers first) so each ticket's blocking edges can reference real identifiers. For each ticket:

1. **Create the issue in its home repo**: `gh issue create -R <owner>/<repo> ...`, using the issue template below. Because references cross repos, always write blocking references in full `owner/repo#number` form.

   Apply the home repo's own agent-ready triage label, not this repo's: check the home repo's `docs/agents/triage-labels.md` (locally if cloned, else `gh api repos/<owner>/<repo>/contents/docs/agents/triage-labels.md`) for the string it maps to the `ready-for-agent` role, and use that. Only when the home repo has no such mapping, fall back to `ready-for-agent`, creating the label there if it doesn't exist.
2. **Link it as a sub-issue of the parent spec** via the GraphQL API (sub-issues can belong to a different repo than the parent, within the same owner). Get the child's node ID with `gh issue view <issue-number> -R <owner>/<repo> --json id`, then:

   ```
   gh api graphql -f query='mutation($parent: ID!, $child: ID!) {
     addSubIssue(input: { issueId: $parent, subIssueId: $child }) { issue { number } }
   }' -f parent=<parent-node-id> -f child=<child-node-id>
   ```

3. **Link its blocking edges natively** — the "Blocked by" text in the body is for human readers; the tracker-level guard is the native relationship. For each blocker (you already have both node IDs from creation order):

   ```
   gh api graphql -f query='mutation($blocked: ID!, $blocker: ID!) {
     addBlockedBy(input: { issueId: $blocked, blockingIssueId: $blocker }) { issue { number } }
   }' -f blocked=<this-ticket-node-id> -f blocker=<blocking-ticket-node-id>
   ```

4. **Add it to the Project (V2)**: `gh project item-add <project-number> --owner <project-owner> --url <issue-url>`.

When all tickets are published, confirm to the user with a link to the project board and the parent spec, whose sub-issue list now shows the full breakdown grouped by repo. Point out the **frontier** — the tickets with no blockers — as the ones an implementing agent can pick up immediately; this skill's job ends at publishing, it does not implement any ticket.

Do NOT close the parent spec issue, and do not edit its body — linking sub-issues is the only change it receives. Leave every other issue the spec references (parents, epics, related issues) untouched.

<issue-template>

## Parent

A reference to the parent spec issue, in full `owner/repo#number` form.

## What to build

The end-to-end behaviour this ticket makes work, from the user's perspective — not layer-by-layer implementation.

## Acceptance criteria

- [ ] Criterion 1
- [ ] Criterion 2

## Blocked by

- A reference to each blocking ticket in full `owner/repo#number` form, or "None — can start immediately".

</issue-template>

Avoid specific file paths or code snippets — they go stale fast. Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it and note briefly that it came from a prototype. Trim to the decision-rich parts — not a working demo, just the important bits.
