# Research: sources/perfetto/ui/src/widgets/split_panel.ts

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/split_panel.ts`
- Purpose: two-pane splitter supporting horizontal/vertical layouts, controlled/uncontrolled sizing, percentage or pixel sizing, and first/second controlled panel modes.
- Key symbols: discriminated `SplitSize` (`{pixels}` or `{percent}`); `SplitPanelAttrs` exposes `direction`, `controlledPanel`, `initialSplit`, `split`, `minSize`, panel contents, `onResize`.
- Dependencies/integration: uses `ResizeHandle` and flexbox style calculations; internal uncontrolled state is stored in closure variables from factory construction.
- Risks/study notes: `onResizeAbsolute` calls `m.redraw()` during handle movement; `initialSplit` is only read once at factory creation; percentage and pixel semantics vary with `controlledPanel`, so parent code must interpret `onResize` consistently.
