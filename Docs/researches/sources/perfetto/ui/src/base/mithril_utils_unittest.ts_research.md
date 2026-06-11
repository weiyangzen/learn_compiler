# Research: sources/perfetto/ui/src/base/mithril_utils_unittest.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/mithril_utils_unittest.ts`
- Purpose: validates drag gesture state machine and custom Mithril context behavior.
- Important coverage: deadzone failure vs drag start, top-level vs per-gesture handlers, teardown after gesture end, `pointercancel`, default/undefined context values, nested/parallel providers, null/complex values.
- Dependencies: `mithril`, `createContext`, `startDragGesture`, jsdom-based helper shims.
- Integration role: protects two subtle utility subsystems that rely heavily on framework/runtime details.
- Risks: tests stub pointer-capture methods because jsdom lacks them; real-browser differences may still exist.
- Study notes: zero-deadzone gestures start immediately on `pointerdown`, so a click becomes a drag end, not a drag failure.
