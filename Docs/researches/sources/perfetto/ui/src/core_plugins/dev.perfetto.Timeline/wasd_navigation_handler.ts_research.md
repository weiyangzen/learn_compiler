# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/wasd_navigation_handler.ts

Source group: `group-007583-a6af9c419db0`
Grouped report: `Docs/researches/groups/group-007583-a6af9c419db0_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/wasd_navigation_handler.ts`
- Purpose: keyboard-driven pan/zoom controller using springy animations.
- Important symbols/config: motion constants (`INITIAL_PAN_STEP_PX`, `INITIAL_ZOOM_STEP`, `SNAP_FACTOR`, `ACCELERATION_PER_MS`, `DEFAULT_ANIMATION_DURATION`), `Pan`/`Zoom` enums, and `KeyboardNavigationHandler`.
- Dependencies/integration: listens on `document.body` and a specific timeline element, uses `KeyMapping`, `Animation`, `currentTargetOffset`, and `elementIsEditable`.
- Risks/study notes: zoom depends on recent mouse X position, so keyboard zoom before mouse movement does nothing. It explicitly guards a Chrome bug where non-`KeyboardEvent` objects can hit the handler.
