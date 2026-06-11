# Research: sources/perfetto/ui/src/plugins/dev.perfetto.InsightsPage/index.ts

Source group: `group-007598-3ce0cd282691`
Grouped report: `Docs/researches/groups/group-007598-3ce0cd282691_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.InsightsPage/index.ts`
- Purpose: registers an `/insights` page and sidebar menu entry.
- Important symbols: plugin id `dev.perfetto.InsightsPage`, page route `/insights`.
- Dependencies: Mithril, `InsightsPage`, page/sidebar registration APIs.
- Integration role: routing shell only.
- Risks: page is effectively empty unless `InsightsPage` is expanded elsewhere.
- Study notes: sidebar section is `current_trace` with icon `insights`.
