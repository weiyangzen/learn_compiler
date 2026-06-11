# Research: sources/perfetto/ui/src/core/embedder/embedder.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/core/embedder/embedder.ts`
- Purpose: type contract for embedder-specific customization.
- Important symbols: `EmbedderExtensionServer`, `BrandingBadge`, and `Embedder` interface.
- Dependencies/integration: shapes what `AppImpl` can request from an embedder: analytics ID, default extension server, branding badge, and default plugin list.
- Risks/study notes: `BrandingBadge.image` is restricted to data URIs by comment, but no validator is shown here.
