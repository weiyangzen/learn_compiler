# Research: sources/sysprof/src/sysprof/sysprof-marks-section-model.c

Source group: `group-007640-0eb29006387d`
Grouped report: `Docs/researches/groups/group-007640-0eb29006387d_research.md`

## `sources/sysprof/src/sysprof/sysprof-marks-section-model.c`
Purpose: session-backed aggregate model for marks UI, exposing raw and filtered group/catalog/mark list models while itself implementing `GListModel` over visible sorted marks. Important symbols: `sysprof_marks_section_model_connect()` builds a GTK model pipeline using expression-map, flatten, filter-list, and sort-list models; visibility filtering is based on `SysprofMarksSectionModelItem.visible`; session changes tear down and rebuild all derived models. Dependencies: `SysprofSession`, `SysprofDocument`, `SysprofExpressionMapModel`, GTK list-model/filter/sorter infrastructure. Integration role: central data source for marks chart, summary, and table views. Risks/study notes: heavy composition makes ownership/signal lifetimes important; there is no explicit unhook for the `"items-changed"` signal on `filtered_marks`, relying on object disposal.
