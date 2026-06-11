# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/help.ts

Source group: `group-007592-07036deb9975`
Grouped report: `Docs/researches/groups/group-007592-07036deb9975_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/help.ts`
- Purpose: simple help/landing panel combining quick-start cards with `TableList`.
- Important symbols: `DataExplorerHelpAttrs`, `DataExplorerHelp`, `renderGettingStarted`.
- Dependencies: Mithril, `SqlModules`, `TableList`, `Card`/`CardStack`.
- Integration role: likely shown when no node is selected or as a side-panel onboarding view.
- Risks: local `searchQuery` state is component-owned and not persisted externally.
- Study notes: getting-started copy encodes intended workflow: add source, configure node, view results.
