# Research: sources/sysprof/src/libsysprof-capture/sysprof-capture-condition.c

Source group: `group-007631-d4d1a96a12cb`
Grouped report: `Docs/researches/groups/group-007631-d4d1a96a12cb_research.md`

## `sources/sysprof/src/libsysprof-capture/sysprof-capture-condition.c`
- Purpose: implements a small reference-counted predicate AST for filtering capture frames.
- Key symbols/config: internal node types include `AND`, `OR`, type/time/pid/counter/file predicates; `sysprof_capture_condition_match()` dispatches by frame type and contents; constructors deep-copy input arrays/strings and return `NULL` on allocation failure.
- Dependencies/integration: depends on capture frame structs from `sysprof-capture-types.h` and is consumed by `SysprofCaptureCursor`.
- Risks/study notes: matching is linear over lists/counters and not indexed; one bug-worthy detail is `new_where_type_in()` returns `NULL` on allocation failure without freeing `self`, unlike some other constructors.
