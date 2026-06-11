# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/navigation_sidepanel.ts

Source group: `group-007592-07036deb9975`
Grouped report: `Docs/researches/groups/group-007592-07036deb9975_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/navigation_sidepanel.ts`
- Purpose: renders landing-side navigation with template actions, tutorial/example launchers, and recent graphs.
- Important symbols: `createKeyboardHandler`, `renderActionCard`, `renderListItem`, `NavigationSidePanelAttrs`, `NavigationSidePanel`.
- Dependencies: Mithril, `Card`/`CardStack`, `Icon`, `EXAMPLE_GRAPHS`, `RecentGraphsSection`.
- Integration role: entry-point UI when no node is selected; routes users into empty/smart graphs, tutorials, solutions, or recent saved graphs.
- Risks: content is conditionally hidden entirely when `selectedNode` exists, so panel behavior depends on higher-level selection state.
- Study notes: keyboard accessibility is explicitly handled for Enter/Space on card-like buttons.
