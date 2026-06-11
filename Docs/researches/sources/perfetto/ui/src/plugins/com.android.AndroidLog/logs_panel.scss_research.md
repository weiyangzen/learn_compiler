# Research: sources/perfetto/ui/src/plugins/com.android.AndroidLog/logs_panel.scss

Source group: `group-007585-34ceb03523c5`
Grouped report: `Docs/researches/groups/group-007585-34ceb03523c5_research.md`

## `sources/perfetto/ui/src/plugins/com.android.AndroidLog/logs_panel.scss`
- Purpose: log-panel row color scheme and highlight styling.
- Key symbols/config: `log-level-color()` Sass helper; `.pf-logs-panel__row--{debug,verbose,info,warn,error,fatal,highlighted}`.
- Dependencies: imported through plugin styles.
- Integration role: maps log priorities to visual emphasis in the grid.
- Risks/study notes: uses `color-mix`, so rendering depends on browser support; highlighting is a background only, layered on top of priority text color.
