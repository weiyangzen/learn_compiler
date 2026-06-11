# Research: sources/sysprof/src/libsysprof/timsort/gtktimsortprivate.h

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/timsort/gtktimsortprivate.h`
- Private header declaring `GtkTimSort`, `GtkTimSortRun`, pending-run stack capacity, and the incremental sort API.
- Important state: element size, comparator/data, current base/remaining size, merge tuning, temp storage, and fixed-size run stack of `GTK_TIM_SORT_MAX_PENDING`.
- Study note: comments document the stack-capacity rationale and are relevant to algorithmic safety for very large arrays.
