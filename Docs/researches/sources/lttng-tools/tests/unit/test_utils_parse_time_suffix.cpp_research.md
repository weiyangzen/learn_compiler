# Research: sources/lttng-tools/tests/unit/test_utils_parse_time_suffix.cpp

Source group: `group-007348-a0f9ad5e5862`
Grouped report: `Docs/researches/groups/group-007348-a0f9ad5e5862_research.md`

## `sources/lttng-tools/tests/unit/test_utils_parse_time_suffix.cpp`
- Purpose: covers duration parsing into microseconds for bare values and `us/ms/s/m/h` suffixes.
- Important symbols: `utils_parse_time_suffix()`, valid/invalid tables, `PRIu64` formatting.
- Dependencies: `common/utils.hpp`.
- Integration role: locks down CLI/config parsing for time-based options.
- Risks/study notes: accepted syntax is stricter than size parsing: hex forms are rejected, `ns` is rejected, and suffix case matters. The valid table also documents acceptance of `+5` and leading-zero decimal strings.
