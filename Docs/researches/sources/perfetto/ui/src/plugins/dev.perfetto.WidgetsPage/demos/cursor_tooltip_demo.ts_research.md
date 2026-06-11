# Research: sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/cursor_tooltip_demo.ts

Source group: `group-007603-7b8419b93d1a`
Grouped report: `Docs/researches/groups/group-007603-7b8419b93d1a_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/cursor_tooltip_demo.ts`
- Purpose: demonstrates `CursorTooltip` following mouse hover over a region.
- Important symbols/config: local `CursorTooltipShowcase()` closure with `show` boolean toggled by `onmouseover`/`onmouseout`; `cursorTooltip()` renders it through the showcase.
- Dependencies/integration: `CursorTooltip`, Mithril, shared harness.
- Risks/study notes: hover state is mouse-only; no keyboard/touch path is shown. Useful mainly for positioning behavior.
