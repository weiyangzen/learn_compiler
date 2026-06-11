# Research: sources/perfetto/ui/src/base/zoned_interaction_handler.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/base/zoned_interaction_handler.ts`
Purpose: declarative interaction manager for canvas-like regions with click, drag, wheel, cursor, and modifier-aware behavior. Important symbols: `Zone`, `DragConfig`, `ZonedInteractionHandler`, sticky `currentGesture`, cursor updates, touch integration via `convertTouchIntoMouseEvents`, and hit-testing with `Rect2D`. Dependencies/integration: uses DOM helpers, geometry types, touch translator, and mutable per-frame `update()` calls from rendering code. Risks/study notes: zone order defines precedence; drag continuity relies on stable `id`; drag start callback exists in types but is never invoked in visible implementation.
