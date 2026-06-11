# Research: sources/sysprof/src/sysprof/sysprof-sidebar.c

Source group: `group-007641-0a9515b954d7`
Grouped report: `Docs/researches/groups/group-007641-0a9515b954d7_research.md`

## `sources/sysprof/src/sysprof/sysprof-sidebar.c`
Purpose: Sidebar widget that mirrors a `GtkStack` of `SysprofSection` pages into a selectable list.
Important symbols/configuration: `stack_signals` tracks bind/unbind of a target `GtkStack`; `sysprof_sidebar_create_row()` builds rows from section title/icon/indicator; row activation switches stack visible child; header function inserts separators when section category changes.
Dependencies/integration: Assumes stack pages contain `SysprofSection` children; uses `gtk_list_box_bind_model()` over `gtk_stack_get_pages()`.
Risks/study notes: Selection initializes to row 0 on bind regardless of stack’s preexisting visible page; row keeps an extra `"SECTION"` data ref for later lookup.
