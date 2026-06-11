# Research: sources/perfetto/ui/src/widgets/track_shell.ts

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/track_shell.ts`
- Purpose: UI shell for track rows, handling collapse/expand, sticky summary layout, content-mouse interactions, drag-reorder affordances, and crash reporting popup.
- Key symbols: `TrackShellAttrs` includes title/subtitle, collapse state, height, chips/buttons, error, summary/lite/highlight/reorderable modes, pointer callbacks, and tree-move callbacks.
- Dependencies/integration: uses geometry helpers (`currentTargetOffset`, `Bounds2D`, `Vector2D`, `clamp`), Mithril utilities, `Button`/`ButtonBar`, `Chip`, `Popup`, `Stack`, semantic `Icons`; `renderCrashButton()` opens a popup whose action rethrows the stored error.
- Important implementation: shell click toggles collapse and may request instant scroll-into-view on update; content click suppresses propagation after drag-selection heuristics or if `onTrackContentClick` returns true; drag/drop zones differ for summary tracks (thirds) vs regular tracks (halves).
- Risks/study notes: selection-detection threshold is heuristic (`manhattanDistance > 1`); crash-report button literally throws `error`, so callers must rely on global error capture; `getTargetContainerSize()` uses `event.target`, not `currentTarget`, which may vary if nested content exists.
