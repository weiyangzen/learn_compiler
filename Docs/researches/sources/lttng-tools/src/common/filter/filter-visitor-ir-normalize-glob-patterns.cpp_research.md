# Research: sources/lttng-tools/src/common/filter/filter-visitor-ir-normalize-glob-patterns.cpp

Source group: `group-007333-bbcfb048ce0f`
Grouped report: `Docs/researches/groups/group-007333-bbcfb048ce0f_research.md`

## `sources/lttng-tools/src/common/filter/filter-visitor-ir-normalize-glob-patterns.cpp`
- Purpose: canonicalizes globbing literal strings in IR.
- Important symbols/config: `normalize_glob_patterns` mutates `IR_DATA_STRING` loads whose type is `IR_LOAD_STRING_TYPE_GLOB_STAR_END` or `IR_LOAD_STRING_TYPE_GLOB_STAR` using `strutils_normalize_star_glob_pattern`.
- Dependencies/integration/risks: relies on string-type classification set during IR generation. This is a mutating cleanup pass before validation/bytecode emission; callers must assume string buffers are owned and writable.
