# Research: sources/lttng-tools/tests/utils/testapp/gen-data-pending.cpp

Source group: `group-007349-ef62b5e3d1f4`
Grouped report: `Docs/researches/groups/group-007349-ef62b5e3d1f4_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-data-pending.cpp`
Purpose: thin CLI wrapper around `lttng_data_pending()`.

Important symbols/configuration: `assert(argc >= 2)` and direct call `lttng_data_pending(argv[1])`.

Dependencies/integration: links against `liblttng-ctl`; likely used by tests probing consumer flush/data-pending semantics.

Risks: ignores the function return value and uses `assert` for argument validation, so release builds may accept missing args poorly.

Study notes: intentionally minimal; its value is exposing a library call as a testable process boundary.
