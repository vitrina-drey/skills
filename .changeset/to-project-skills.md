---
"mattpocock-skills": minor
---

Add `/v-to-project-spec` and `/v-to-project-tickets` — the multi-repo variant of the spec/tickets chain, built on GitHub Projects (V2).

- **`/v-to-project-spec`** publishes the spec issue and adds it to the configured Project (V2) board. The board reference (owner + number) is discovered from the Projects linked to the repo (`gh repo view --json projectsV2`) and recorded in `docs/agents/project-v2.md`.
- **`/v-to-project-tickets`** breaks that spec issue into tracer-bullet sub-issues, each created in its **home repo** — the one repo whose code it changes — linked natively to the parent spec (`addSubIssue`) and to its blockers (`addBlockedBy`), labelled with the home repo's own agent-ready label vocabulary, and added to the board. Slices that cross repo boundaries split at the boundary, consumer blocked by provider.

Both are user-invoked and require GitHub with the `project` token scope.
