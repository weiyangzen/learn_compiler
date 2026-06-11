# Research: sources/lttng-tools/src/common/health/health.cpp

Source group: `group-007333-bbcfb048ce0f`
Grouped report: `Docs/researches/groups/group-007333-bbcfb048ce0f_research.md`

## `sources/lttng-tools/src/common/health/health.cpp`
- Purpose: implements daemon/app thread liveness monitoring using per-thread TLS state plus a global registry.
- Important symbols/config: `health_app`, TLS `thread_local health_state`, `health_app_create/destroy`, `health_check_state`, `health_register`, `health_unregister`, and internal time-delta validation logic.
- Dependencies/integration/risks: depends on list management, atomics, and external defaults/clock helpers. Integration role is watchdog infrastructure. Risk: `time_diff()` appears to compute nanosecond borrow incorrectly (`tv_sec` used where `tv_nsec` is expected), which could skew timeout checks.
