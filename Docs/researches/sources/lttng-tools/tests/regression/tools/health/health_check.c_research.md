# Research: sources/lttng-tools/tests/regression/tools/health/health_check.c

Source group: `group-007345-19a363b1ac0a`
Grouped report: `Docs/researches/groups/group-007345-19a363b1ac0a_research.md`

## `sources/lttng-tools/tests/regression/tools/health/health_check.c`
- Purpose: standalone health-query client for sessiond, consumerd, and optionally relayd.
- Important symbols: `check_component()`, `check_sessiond()`, `check_consumerd()`, `check_relayd()`, and `--relayd-path=...`.
- Dependencies: `lttng/health.h` public API and daemon-specific health endpoints.
- Integration role: used by shell tests to turn daemon health states into exit codes and human-readable thread failure messages.
- Risks: `status |= ...` in `main()` collapses detailed failures into a bitwise aggregate; consumer thread names are indexed by enum order and must stay synchronized with the library.
- Study note: `ok_if_not_running` distinguishes “component absent” from “component unhealthy”.
