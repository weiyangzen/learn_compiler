# Research: sources/perfetto/ui/src/core/embedder/create_embedder.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/core/embedder/create_embedder.ts`
- Purpose: picks an embedder implementation based on current origin.
- Important symbols/config: `createEmbedder()` returns `PerfettoUiEmbedder` for `.perfetto.dev`, `http://localhost:*`, and `http://127.0.0.1:*`, else `DefaultEmbedder`.
- Dependencies/integration: determines analytics ID, default extension server, branding, and default plugins for `AppImpl`.
- Risks/study notes: origin matching is string-based and excludes HTTPS localhost patterns in visible code.
