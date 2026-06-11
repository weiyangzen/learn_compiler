# Research: sources/perfetto/ui/src/core/side_panel_manager.ts

Source group: `group-007581-c68934eea2d9`
Grouped report: `Docs/researches/groups/group-007581-c68934eea2d9_research.md`

## `sources/perfetto/ui/src/core/side_panel_manager.ts`
- Purpose: registry and visibility/current-tab state for a side panel.
- Important symbols/config: `registerTab`, `showTab`, `visible`, `currentTabUri`, `resolveTab`, `registeredTabs`.
- Dependencies/integration: trace/app proxies expose this to plugins for side-panel tabs.
- Risks/study notes: duplicate `uri` registration silently overwrites because raw `Map.set` is used. `showTab()` warns instead of throwing on unknown tabs.
