# Research: sources/sysprof/src/sysprof/sysprof-logs-section.c

Source group: `group-007640-0eb29006387d`
Grouped report: `Docs/researches/groups/group-007640-0eb29006387d_research.md`

## `sources/sysprof/src/sysprof/sysprof-logs-section.c`
Purpose: logs/results section widget showing log records in a `GtkColumnView` and synchronizing chart-layer activation back to the table. Important symbols: `sysprof_logs_section_activate_layer_item_cb()` finds the clicked `SysprofDocumentLog`, selects it, and triggers `"list.scroll-to-item"` on a view child; format helpers convert counts, filtered ints, and `GLogLevelFlags` to display strings. Dependencies: `SysprofSection`, chart APIs, log document types, bitset index, time-label/series/span-layer widgets. Integration role: bridges timeline interactions and tabular log inspection. Risks/study notes: selection lookup is O(n); assumes the column-view model is a `GtkSingleSelection`.
