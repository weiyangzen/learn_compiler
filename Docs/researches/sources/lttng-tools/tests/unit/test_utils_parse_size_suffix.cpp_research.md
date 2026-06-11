# Research: sources/lttng-tools/tests/unit/test_utils_parse_size_suffix.cpp

Source group: `group-007348-a0f9ad5e5862`
Grouped report: `Docs/researches/groups/group-007348-a0f9ad5e5862_research.md`

## `sources/lttng-tools/tests/unit/test_utils_parse_size_suffix.cpp`
- Purpose: covers numeric size parsing with decimal, octal, hexadecimal, and `k/K/M/G` suffixes.
- Important symbols: `utils_parse_size_suffix()`, valid/invalid input tables.
- Dependencies: `common/utils.hpp`.
- Integration role: defines CLI/config parser expectations for size-valued options.
- Risks/study notes: suffix handling is case-sensitive in places (`g` invalid, `G` valid). Overflow and malformed-base cases are explicitly asserted as failures.
