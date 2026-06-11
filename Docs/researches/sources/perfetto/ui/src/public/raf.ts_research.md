# Research: sources/perfetto/ui/src/public/raf.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/public/raf.ts`
- Purpose: abstraction for scheduling full/canvas redraws and subscribing to canvas redraw events.
- Important symbols: `Raf.scheduleFullRedraw`, `scheduleCanvasRedraw`, `addCanvasRedrawCallback`.
- Integration role: decouples rendering triggers from direct `requestAnimationFrame` use.
- Risk/study note: minimal API; lifetime/disposal responsibilities are left to consumers.
