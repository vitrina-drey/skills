---
"mattpocock-skills": major
---

**Breaking:** every skill in `engineering/` and `productivity/` is renamed with a `v-` prefix — e.g. `/to-spec` is now `/v-to-spec`, `/grilling` is now `/v-grilling`. The one exception is `setup-matt-pocock-skills`, renamed to `/setup-vitrina-skills` (no prefix).

Folders, frontmatter `name:` fields, `plugin.json`'s `skills` array, docs pages (`docs/<bucket>/v-<name>.md`), the top-level and bucket READMEs, and `ask-matt`'s routing all move to the new names. Cross-skill references (`/implement` driving `/tdd`, etc.) are updated throughout. GitHub label conventions used by `triage` and `wayfinder` (`needs-triage`, `wayfinder:map`, `wayfinder:<type>`) are untouched — only slash-command names change.

Anyone with these skills installed needs to reinstall or re-link under the new names; old command names no longer exist.
