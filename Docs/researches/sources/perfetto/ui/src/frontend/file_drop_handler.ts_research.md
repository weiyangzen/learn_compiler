# Research: sources/perfetto/ui/src/frontend/file_drop_handler.ts

Source group: `group-007583-a6af9c419db0`
Grouped report: `Docs/researches/groups/group-007583-a6af9c419db0_research.md`

## `sources/perfetto/ui/src/frontend/file_drop_handler.ts`
- Purpose: installs global drag-and-drop handling to open a trace file from the browser window.
- Important symbols/config: `installFileDropHandler()`, module-local `lastDragTarget`, and `dragEventHasFiles`.
- Dependencies/integration: calls `AppImpl.instance.openTraceFromFile(file)` and toggles `document.body.classList` with `filedrag`.
- Risks/study notes: global `window.on*` assignment overrides any prior handlers. Only the first dropped file is used.
