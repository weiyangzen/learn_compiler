# Research: sources/perfetto/ui/src/base/mithril_utils.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/mithril_utils.ts`
- Purpose: Mithril-specific utility layer spanning vnode inspection, visibility gating, lightweight context, and pointer-drag gesture handling.
- Important symbols: `hasChildren`, `childrenValid`, `Passthrough`, `Gate`, `GateDetector`, `MithrilEvent`, `isEmptyVnodes`, `createContext`, `startDragGesture`.
- Dependencies: `mithril`, `assertIsInstance`, DOM `MutationObserver`, pointer events.
- Integration role: shared view/component primitives and interaction patterns for the Perfetto UI.
- Risks: `createContext` uses a mutable module-local `currentContext`; correctness depends on Mithril rendering order and the reset sentinel vnode. `Gate` caches previous children and intentionally suppresses rerenders, which can surprise components. `startDragGesture` forces `m.redraw()` on pointer move/up.
- Study notes: `GateDetector` watches ancestor `data-gate-open` rather than component instances; `startDragGesture` supports per-gesture handler capture via `onDragStart`.
