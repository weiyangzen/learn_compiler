# Research: sources/lttng-tools/src/common/time.cpp

Source group: `group-007336-3c12b2c48cb0`
Grouped report: `Docs/researches/groups/group-007336-3c12b2c48cb0_research.md`

## `sources/lttng-tools/src/common/time.cpp`
Implements time utilities: UTF-8 locale support detection, `timespec_to_ms()`, `timespec_abs_diff()`, local-time formatting to ISO8601-ish and datetime strings, and a C++ wrapper returning `std::string`. UTF-8 support is initialized in a constructor and can be disabled with `LTTNG_NO_UTF_8=1`.
Dependencies include `common/time.hpp`, exception helpers, and locale APIs. Integration role spans timeout computations, logging, chunk naming, and user-visible unit selection.
Risks: formatting uses local time rather than UTC, `timespec_abs_diff()` converts via 64-bit nanoseconds and assumes ranges fit, and UTF-8 detection is heuristic (`LANG`/`setlocale` substring checks).
