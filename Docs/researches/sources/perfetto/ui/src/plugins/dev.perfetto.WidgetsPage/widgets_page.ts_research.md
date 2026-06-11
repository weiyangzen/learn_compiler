# Research: sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/widgets_page.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/widgets_page.ts`
- Purpose: main showcase page component with left-nav section list and per-widget content area.
- Important symbols: `WidgetSection` interface, large `WIDGET_SECTIONS` registry, `WidgetsPageAttrs`, `WidgetsPage.view()`, `currentSection` resolved from `subpage`.
- Dependencies/integration: imports many demo renderers plus `classNames`, `App`, and Mithril; route hash changes drive section switching.
- Risks/study notes: menu navigation mutates `window.location.hash` directly instead of using a router abstraction. `WidgetSection.view` is typed as `(app: App) => m.Children`, but many imported functions ignore the argument; this works by TS function compatibility but is loose API design.
