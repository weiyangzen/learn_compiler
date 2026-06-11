# Research: sources/perfetto/ui/src/base/dom_utils.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/dom_utils.ts`
- Purpose: DOM utility collection for containment, ref lookup, element typing, editability detection, pointer offset math, and disposable event binding.
- Important symbols: `CSSCursor` union, `isOrContains`, `findRef`, `toHTMLElement`, `elementIsEditable`, `currentTargetOffset`, `bindEventListener`.
- Dependencies: `Vector2D` from `geom`.
- Integration role: common DOM plumbing used by interaction and hotkey code.
- Risks: `findRef` interpolates raw `ref` into a CSS selector without escaping; `elementIsEditable` only treats `[contenteditable=true]` as editable, not generic `contenteditable`; `bindEventListener` omits the `options` argument on removal.
- Study notes: `currentTargetOffset` prefers `offsetX/Y` only when target and currentTarget match; otherwise recomputes from bounding rect.
