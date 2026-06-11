# Research: sources/lttng-tools/src/bin/lttng-relayd/testpoint.hpp

Source group: `group-007315-4ad6eae31ee3`
Grouped report: `Docs/researches/groups/group-007315-4ad6eae31ee3_research.md`

## `sources/lttng-tools/src/bin/lttng-relayd/testpoint.hpp`
- Purpose: declares internal testpoints for relay and live thread fault-injection/instrumentation.
- Important symbols/config:
  - `TESTPOINT_DECL(...)` for dispatcher, worker, listener, and live-thread variants.
- Dependencies:
  - `common/testpoint/testpoint.hpp`.
- Integration role:
  - Thread startup functions in `main.cpp` consult these hooks to force test failures.
- Risks:
  - None in normal runtime; they matter for deterministic failure-path coverage.
- Study notes:
  - Useful when tracing why thread startup code contains early `testpoint(...)` exits.
