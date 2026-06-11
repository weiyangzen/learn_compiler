# Research: sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/tooltip_demo.ts

Source group: `group-007603-7b8419b93d1a`
Grouped report: `Docs/researches/groups/group-007603-7b8419b93d1a_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/tooltip_demo.ts`
- Purpose: demo for hover-triggered `Tooltip` positioning and decoration.
- Important symbols/config: `renderTooltip()`, `PopupPosition`, `showArrow`, `offset`, `edgeOffset`, `trigger: m(Icon, {icon: 'Warning'})`.
- Dependencies/integration: `Tooltip`, `Icon`, popup-position enum, showcase helpers.
- Risks/study notes: icon name casing (`'Warning'`) is notable because many other demos use lowercase material names; correctness depends on `Icon` implementation accepting that form.
