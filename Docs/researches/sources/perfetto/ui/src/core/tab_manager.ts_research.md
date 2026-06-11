# Research: sources/perfetto/ui/src/core/tab_manager.ts

Source group: `group-007581-c68934eea2d9`
Grouped report: `Docs/researches/groups/group-007581-c68934eea2d9_research.md`

## `sources/perfetto/ui/src/core/tab_manager.ts`
- Purpose: registry and lifecycle manager for bottom drawer tabs and details panels.
- Important symbols/config: `registerTab`, `addDefaultTab`, `showTab`, `hideTab`, `resolveTabs`, `tabPanelVisibility`, `DrawerPanelVisibility`.
- Dependencies/integration: used by `TraceImpl`; `load_trace.ts` opens default tabs via `decideTabs`. Tabs can be ephemeral and auto-unregister on hide/dispose.
- Risks/study notes: `current_selection` is a special permanent tab. `showTab()` auto-expands the drawer only until the user manually changes visibility once.
