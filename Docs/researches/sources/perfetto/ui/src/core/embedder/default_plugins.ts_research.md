# Research: sources/perfetto/ui/src/core/embedder/default_plugins.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/core/embedder/default_plugins.ts`
- Purpose: canonical list of plugin IDs enabled by default.
- Important symbols/config: large exported `defaultPlugins` array plus policy comments for admitting plugins into the list.
- Dependencies/integration: consumed by both embedder implementations.
- Risks/study notes: this file is configuration-only but operationally important; order may matter for UX expectations even though no explicit semantics are shown.
