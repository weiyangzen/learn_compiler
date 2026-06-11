# Research: sources/perfetto/ui/src/bigtrace/layout/sidebar.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/bigtrace/layout/sidebar.ts`
Purpose: BigTrace sidebar navigation with collapsible sections and route-aware active items. Important symbols: `SIDEBAR_SECTIONS`, `SidebarMenuItem`, `Sidebar`, `_sectionExpanded`, and use of `setRoute()` for title-home navigation. Dependencies/integration: uses shared sidebar SCSS, asset loading for the logo, `Icon`, `classNames`, and local router/routes. Risks/study notes: expansion state is component-local/in-memory only; item clicks rely on provided `href` plus optional `onclick`.
