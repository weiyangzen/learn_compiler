# Research: sources/perfetto/ui/src/widgets/tabs.scss

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/tabs.scss`
- Purpose: modern tab system styling with active tabs, hover menu buttons, rename input, drag/drop markers, and right-side toolbar support.
- Key styling: root is full-height column; active tab overlaps bottom border; wrapper modifiers indicate drag source and drop-before/after positions.
- Integration: matches stateful behaviors in `tabs.ts`.
- Risks/study notes: drag indicators are box-shadow based; `display: contents` on wrappers is used for drag/drop class plumbing and may have browser/accessibility caveats.
