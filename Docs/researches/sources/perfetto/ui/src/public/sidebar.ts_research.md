# Research: sources/perfetto/ui/src/public/sidebar.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/public/sidebar.ts`
- Purpose: public API and fixed-section schema for the left sidebar.
- Important symbols: `SIDEBAR_SECTIONS`, `SidebarManager`, discriminated `SidebarMenuItem` union.
- Integration role: lets commands, actions, and links be surfaced in structured sidebar sections with dynamic labels/disabled states.
- Risk/study note: several menu-item properties are per-render callbacks, so heavy computations there would affect UI performance.
