# Research: sources/lttng-tools/tests/unit/test_utils_cpu_mask.cpp

Source group: `group-007348-a0f9ad5e5862`
Grouped report: `Docs/researches/groups/group-007348-a0f9ad5e5862_research.md`

## `sources/lttng-tools/tests/unit/test_utils_cpu_mask.cpp`
- Purpose: table-driven tests for parsing CPU mask strings and extracting the maximum CPU id.
- Important symbols: `utils_get_max_cpu_id_from_mask()`, `lttng::c_string_view`, `TestCase { value, expected, should_throw }`.
- Dependencies: `common/utils.hpp`, C++ exceptions, TAP.
- Integration role: defines accepted mask syntax, including ranges, commas, newline termination, and exceptional cases.
- Risks/study notes: semantics are intentionally visible through edge cases like `"12-11"` yielding `11` and `"-2"` yielding `2`; readers should study those cases because they imply non-obvious parser normalization.
