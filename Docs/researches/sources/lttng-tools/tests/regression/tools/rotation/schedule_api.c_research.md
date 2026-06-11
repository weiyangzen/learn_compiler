# Research: sources/lttng-tools/tests/regression/tools/rotation/schedule_api.c

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/tools/rotation/schedule_api.c`
- Purpose: TAP C test for the session rotation schedule control API, covering argument validation, uninitialized schedules, getters, and add/list/remove flows for size-threshold and periodic schedules.
- Important symbols: `schedules_equal()` compares schedule type plus either threshold or period; `SIZE_THRESHOLD_BYTES` and `PERIODIC_TIME_US` provide canonical test values; `session_name` is injected from `argv[1]`.
- Dependencies/integration: uses `lttng/lttng.h` rotation APIs plus `tap/tap.h`; assumes an existing session name passed by the harness and validates list results via `lttng_session_list_rotation_schedules()`.
- Risks/study notes: tests only single-schedule happy paths and invalid inputs, not duplicate schedules or mixed schedule lists; `schedules_equal()` hard-fails on unknown schedule types, so new schedule kinds would require test updates.
