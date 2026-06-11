# Research: sources/lttng-tools/src/common/filter/filter-visitor-ir-validate-globbing.cpp

Source group: `group-007333-bbcfb048ce0f`
Grouped report: `Docs/researches/groups/group-007333-bbcfb048ce0f_research.md`

## `sources/lttng-tools/src/common/filter/filter-visitor-ir-validate-globbing.cpp`
- Purpose: enforces globbing-specific comparison rules on IR string literals.
- Important symbols/config: `validate_globbing` implements two rules: full-star glob patterns cannot be compared against another non-plain glob, and full-star globbing is only legal with `==` / `!=`.
- Dependencies/integration/risks: complements `normalize_glob_patterns` and string type classification from IR generation. Compatibility exception is visible: “star only at end” patterns are treated more leniently for backward compatibility.
