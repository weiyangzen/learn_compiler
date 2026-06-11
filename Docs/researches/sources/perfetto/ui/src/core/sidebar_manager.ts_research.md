# Research: sources/perfetto/ui/src/core/sidebar_manager.ts

Source group: `group-007581-c68934eea2d9`
Grouped report: `Docs/researches/groups/group-007581-c68934eea2d9_research.md`

## `sources/perfetto/ui/src/core/sidebar_manager.ts`
- Purpose: registry and visibility state for sidebar menu items.
- Important symbols/config: `SidebarMenuItemInternal`, `addMenuItem`, `visible`, `toggleVisibility`; ids are generated as `sidebar_N`.
- Dependencies/integration: `TraceImpl` wraps app sidebar registration so trace-scoped items are disposed on trace unload.
- Risks/study notes: visibility toggling is disabled entirely when sidebar is configured disabled.
