# Research: sources/perfetto/ui/src/widgets/resize_handle.scss

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/resize_handle.scss`
- Purpose: minimal visual and hitbox styling for draggable resize dividers.
- Key styling/config: uses pseudo-elements to make a 1px visible line easier to grab; `--vertical` means horizontal bar for row-resize, `--horizontal` means vertical bar for col-resize.
- Integration: paired with `ResizeHandle` pointer logic and `SplitPanel`.
- Risks/study notes: hover affordance is entirely pseudo-element based; layout consumers must provide appropriate container sizing.
