# Research: sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/anchor_demo.ts

Source group: `group-007603-7b8419b93d1a`
Grouped report: `Docs/researches/groups/group-007603-7b8419b93d1a_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/anchor_demo.ts`
- Purpose: demonstrates `Anchor` as an internal/external link with optional icon, inline-text embedding, and long-label overflow behavior.
- Important symbols/config: `anchor()`, `Icons.ExternalLink`, `href`, `target: '_blank'`, `showInlineWithText`, `long`.
- Dependencies/integration: uses `Anchor`, semantic icon constants, and `renderWidgetShowcase`.
- Risks/study notes: demo hardcodes external docs URL and blank-target behavior; long-text mode is useful for checking wrapping/overflow semantics of the widget.
