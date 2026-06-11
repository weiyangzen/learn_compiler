# Research: sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/drawer_panel_demo.ts

Source group: `group-007603-7b8419b93d1a`
Grouped report: `Docs/researches/groups/group-007603-7b8419b93d1a_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/drawer_panel_demo.ts`
- Purpose: showcases `DrawerPanel` in simple mode (`drawerContent`) and tabbed mode (`tabs`).
- Important symbols/config: `renderDrawerPanel()`, `DrawerTab`, `leftHandleContent`, `closable`, `onTabChange`, `onTabClose`.
- Dependencies/integration: uses `DrawerPanel`, `Button`, and the widget-showcase wrapper.
- Risks/study notes: callbacks only log to console; no persistent tab-close mutation is modeled, so it focuses on shell behavior rather than full tab lifecycle.
