# Research: sources/sysprof/src/libsysprof/timsort/gtktimsort.c

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/timsort/gtktimsort.c`
- Front-end/state-management layer for incremental TimSort, including initialization, temp-buffer growth, progress estimation, pending-run bookkeeping, and dispatch to specialized step functions.
- Important configuration: `MIN_MERGE`, `MIN_GALLOP`, `compute_min_run()`, `gtk_tim_sort_set_max_merge_size()`, `gtk_tim_sort_get_runs()/set_runs()`, and compile-time inclusion of `gtktimsort-impl.c`.
- Integration role: reusable stable sort implementation with both one-shot `gtk_tim_sort()` and stepwise/incremental APIs.
- Study note: `max_merge_size` is a deliberate cooperative-scheduling knob, useful where large merges would block a main loop.
