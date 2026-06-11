# Research: sources/perfetto/ui/src/base/touchscreen_handler.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/base/touchscreen_handler.ts`
Purpose: translate raw touch gestures into higher-level pan, pinch-zoom, and mouse-emulation callbacks/events. Important symbols: `TouchscreenHandler`, gesture `mode`, `PAN_TIMEOUT_MS`, `convertTouchIntoMouseEvents()`, and `withInertia()`. Dependencies/integration: uses disposable/event-binding helpers and dispatches synthetic `MouseEvent`/`WheelEvent` to unify touch with existing mouse-driven UI handlers. Risks/study notes: pinch takes precedence and cannot downgrade, mouse-emulation/pan is timing-sensitive, inertia cancellation handles only the generated animation loop, and gesture comments are effectively part of the state machine spec.
