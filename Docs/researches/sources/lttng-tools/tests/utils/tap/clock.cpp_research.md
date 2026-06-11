# Research: sources/lttng-tools/tests/utils/tap/clock.cpp

Source group: `group-007349-ef62b5e3d1f4`
Grouped report: `Docs/researches/groups/group-007349-ef62b5e3d1f4_research.md`

## `sources/lttng-tools/tests/utils/tap/clock.cpp`
Purpose: tiny monotonic clock helper used by TAP shell tooling to print high-resolution elapsed time.

Important symbols/configuration: `lttng_clock_gettime(CLOCK_MONOTONIC, &t)` and `fmt::print("{}.{:09d}\n", ...)`.

Dependencies/integration: depends on internal `common/time.hpp` and `common/format.hpp`; invoked by `tap-driver.sh` and `tap.sh` for timing blocks.

Risks: returns raw clock-gettime error code and prints nothing on failure, so callers must tolerate empty output or failure propagation.

Study notes: this avoids shell/date portability issues and aligns TAP timing with the project’s own clock wrapper.
