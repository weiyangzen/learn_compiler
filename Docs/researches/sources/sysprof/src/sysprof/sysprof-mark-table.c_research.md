# Research: sources/sysprof/src/sysprof/sysprof-mark-table.c

Source group: `group-007640-0eb29006387d`
Grouped report: `Docs/researches/groups/group-007640-0eb29006387d_research.md`

## `sources/sysprof/src/sysprof/sysprof-mark-table.c`
Purpose: table view for marks, with row activation selecting the corresponding session time span. Important symbols: `sysprof_mark_table_activate_cb()` loads the activated `SysprofDocumentMark`, constructs `[begin, begin+duration]`, and calls `sysprof_session_select_time()` if non-zero duration; `session` is the only public property. Dependencies: session, time-filter model, time label, column-view template resources/CSS. Integration role: tabular companion to mark charts. Risks/study notes: activation selects but does not zoom; zero-duration marks are ignored.
