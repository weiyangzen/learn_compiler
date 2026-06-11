# Research: sources/perfetto/ui/src/widgets/resize_handle.ts

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/resize_handle.ts`
- Purpose: reusable pointer-capture resize handle that reports deltas and absolute offsets.
- Key symbols: `ResizeHandleAttrs` supports `onResize`, `onResizeAbsolute`, start/end callbacks, and `direction`; internal state stores prior pointer coordinate and the handle element.
- Dependencies/integration: relies on pointer capture and `offsetParent` geometry; used by `SplitPanel`.
- Risks/study notes: `handleElement!` is assumed after `oncreate`; absolute positioning is relative to `offsetParent`, so parent CSS positioning is part of the contract; Mithril redraw is suppressed on pointermove for performance.
