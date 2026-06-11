# Research: sources/perfetto/ui/src/widgets/cursor_tooltip.ts

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/cursor_tooltip.ts`
- Purpose: tooltip permanently attached to cursor position using Popper virtual elements and portal mounting.
- Key symbols: `CursorTooltip`, private `VElement` implementing `VirtualElement`, module-level `globalMousePos`, `createPopper`, and document `mousemove` binding managed by `DisposableStack`.
- Dependencies/integration: uses `Portal`, `bindEventListener`, Popper, geometry helpers, `PopupPosition`, and `classNames`.
- Risks/study: `onContentMount` sets the virtual element from `globalMousePos`; behavior before the first mousemove depends on how `Vector2D` handles undefined input, despite `VElement` defaulting to `(0,0)`.
