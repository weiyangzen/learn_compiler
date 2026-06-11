# Research: sources/perfetto/ui/src/core/embedder/default_embedder.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/core/embedder/default_embedder.ts`
- Purpose: baseline embedder for third-party embeddings.
- Important symbols: `DefaultEmbedder` with `analyticsId`, `extensionServer`, and `brandingBadge` all `undefined`, plus `defaultPlugins`.
- Dependencies/integration: supplies conservative defaults to `AppImpl`.
- Risks/study notes: even third-party embeddings still inherit the shared default plugin list.
