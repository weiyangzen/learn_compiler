# Research: sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/tabs_demo.ts

Source group: `group-007603-7b8419b93d1a`
Grouped report: `Docs/researches/groups/group-007603-7b8419b93d1a_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/tabs_demo.ts`
- Purpose: showcase for `Tabs` with close buttons, new-tab button, icons, renaming, reordering, per-tab menu items, and optional right-side content.
- Important symbols/config: `TabEntry`, module-level `tabEntries` and `activeTabKey`, `TabsTab`, `shortUuid()`, handlers `onTabChange`, `onTabClose`, `onTabRename`, `onTabReorder`, `onNewTab`.
- Dependencies/integration: `Tabs`, `Button`, `MenuItem`, semantic icons, showcase helper.
- Risks: module-level mutable tab state persists across rerenders and probably across page revisits. Close/reorder/rename mutate the shared array in place.
- Study notes: good reference for controlled-tab APIs and richer tab-handle features; content is gated per active tab by the underlying widget.
