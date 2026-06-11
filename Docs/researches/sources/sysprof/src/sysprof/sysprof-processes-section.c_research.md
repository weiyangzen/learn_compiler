# Research: sources/sysprof/src/sysprof/sysprof-processes-section.c

Source group: `group-007640-0eb29006387d`
Grouped report: `Docs/researches/groups/group-007640-0eb29006387d_research.md`

## `sources/sysprof/src/sysprof/sysprof-processes-section.c`
Purpose: processes section showing process lifetime/timeline data and a process table, both opening `SysprofProcessDialog` on activation. Important symbols: `show_dialog()` derives dialog title from `sysprof_document_process_dup_title()`; `activate_layer_item_cb()` handles chart activation; `process_table_activate_cb()` handles column-view activation; table sorts by `time_column` ascending on init. Dependencies: process dialog, chart/layer widgets, session/single/time-series models, time labels. Integration role: process-centric inspection entrypoint. Risks/study notes: assumes chart native/window exists for transient parenting; dialog creation is synchronous and per-activation.
