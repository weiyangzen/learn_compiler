# Research: sources/perfetto/ui/src/widgets/split_panel.scss

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/split_panel.scss`
- Purpose: flexbox scaffold for two resizable panes and their resize handle.
- Key styling: root is positioned/overflow-hidden flex container; direction modifiers switch row vs column; child panels set `min-width/min-height: 0`.
- Integration: `position: relative` is explicitly needed because `ResizeHandle` computes offsets from `offsetParent`.
- Risks/study notes: sizing logic lives in TS; CSS mostly enables that logic.
