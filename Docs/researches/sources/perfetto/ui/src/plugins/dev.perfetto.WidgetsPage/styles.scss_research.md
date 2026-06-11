# Research: sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/styles.scss

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/styles.scss`
- Purpose: styles the widgets showcase page layout, menu, options panel, and widget preview container.
- Important symbols/config: BEM-style `.pf-widgets-page` block with `__showcase`, `__options`, `__widget-container`, `__menu`, `__content`; uses Perfetto CSS variables and helper functions like `color_hover()` / `color_active()`.
- Dependencies/integration: loaded by the plugin entrypoint; assumes global theme variables/functions exist in the SCSS pipeline.
- Risks/study notes: layout fixes menu width and widget max height; demo content larger than `500px` will clip/scroll inside container. `overflow: hidden` is repeated in `__options`.
