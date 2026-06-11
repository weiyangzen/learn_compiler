# Research: sources/lttng-tools/tests/unit/test_string_utils.cpp

Source group: `group-007348-a0f9ad5e5862`
Grouped report: `Docs/researches/groups/group-007348-a0f9ad5e5862_research.md`

## `sources/lttng-tools/tests/unit/test_string_utils.cpp`
- Purpose: table-driven coverage for string splitting and `*`-glob helper utilities.
- Important symbols: `strutils_split()`, `strutils_is_star_at_the_end_only_glob_pattern()`, `strutils_is_star_glob_pattern()`, `strutils_normalize_star_glob_pattern()`, `NUM_TESTS 69`.
- Dependencies: `common/string-utils/string-utils.hpp`, dynamic pointer array API.
- Integration role: protects parsing/normalization helpers likely reused in filter patterns and CLI handling.
- Risks/study notes: escaping rules are a major focus, especially backslash handling around delimiters and `*`. Results are content-only; no malformed-memory or allocation-failure paths are covered.
