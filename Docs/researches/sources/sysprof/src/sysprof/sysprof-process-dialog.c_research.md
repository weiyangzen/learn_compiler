# Research: sources/sysprof/src/sysprof/sysprof-process-dialog.c

Source group: `group-007640-0eb29006387d`
Grouped report: `Docs/researches/groups/group-007640-0eb29006387d_research.md`

## `sources/sysprof/src/sysprof/sysprof-process-dialog.c`
Purpose: process-details dialog window for a `SysprofDocumentProcess`. Important symbols: `process` property with getters/setters; `format_address()` formats `SysprofAddress` as hex for template bindings. Dependencies: Adwaita window, `SysprofDocumentProcess`, `SYSPROF_TYPE_THREAD_INFO`. Integration role: detail pop-up opened from process charts/tables. Study note: almost all presentation logic lives in the `.ui`.
