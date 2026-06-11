# Research: sources/perfetto/ui/src/core/raf_scheduler.ts

Source group: `group-007581-c68934eea2d9`
Grouped report: `Docs/researches/groups/group-007581-c68934eea2d9_research.md`

## `sources/perfetto/ui/src/core/raf_scheduler.ts`
- Purpose: central redraw/animation orchestrator for Mithril DOM and canvas rendering.
- Important symbols/config: `scheduleFullRedraw`, `scheduleCanvasRedraw`, `startAnimation`, `addCanvasRedrawCallback`, patched `m.redraw` and `m.mount`, `perfStats`.
- Dependencies/integration: globally mediates UI redraw order: animation callbacks, optional DOM redraw, then canvas redraw, then post-redraw callbacks.
- Risks/study notes: this module monkey-patches Mithril globals, so it is foundational. `syncCanvasRedraw()` guards reentrancy with `isRedrawing`. Mounted components are redrawn manually via `m.render(..., redrawCb)` to preserve Mithril auto-redraw behavior.
