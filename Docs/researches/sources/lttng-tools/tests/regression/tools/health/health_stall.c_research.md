# Research: sources/lttng-tools/tests/regression/tools/health/health_stall.c

Source group: `group-007345-19a363b1ac0a`
Grouped report: `Docs/researches/groups/group-007345-19a363b1ac0a_research.md`

## `sources/lttng-tools/tests/regression/tools/health/health_stall.c`
- Purpose: testpoint override library that stalls targeted daemon threads for `STALL_TIME` seconds instead of returning failure immediately.
- Important symbols: `STALL_TIME`, `do_stall()`, and the same `__testpoint_*` surface as `health_fail.c`.
- Dependencies: preload injection and thread health timeout behavior in the daemons.
- Integration role: simulates hung threads so `health_check` can detect “not responding” states.
- Risks: long fixed stall time can slow suites substantially; identical environment-driven model means concurrent tests must isolate env carefully.
- Study note: unlike `health_fail.c`, these hooks return `0` after sleeping, so the failure signal is purely liveness-based.
