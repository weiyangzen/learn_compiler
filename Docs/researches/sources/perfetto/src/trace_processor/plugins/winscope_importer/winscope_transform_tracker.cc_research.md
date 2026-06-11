# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/winscope_transform_tracker.cc

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/winscope_transform_tracker.cc`
Purpose: deduplicates transform rows in `__intrinsic_winscope_transform`. `GetOrInsertRow` mirrors rect tracker behavior, inserting matrix coefficients only once per unique `TransformMatrix`. Dependencies are storage and transform hashing/equality from `winscope_geometry.h`. Risks/study: exact-double equality again means numerically near-identical transforms will not coalesce.
