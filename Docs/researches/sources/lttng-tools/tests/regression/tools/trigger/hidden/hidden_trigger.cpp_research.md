# Research: sources/lttng-tools/tests/regression/tools/trigger/hidden/hidden_trigger.cpp

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/tools/trigger/hidden/hidden_trigger.cpp`
- Purpose: verifies that implicit triggers created for size-based rotation schedules are hidden from `liblttng-ctl` trigger listings.
- Important symbols: `get_registered_triggers_count()` wraps `lttng_list_triggers()`; `setup_session_with_size_rotation_schedule()` creates a local UST session, enables a channel, starts tracing, adds a size-threshold rotation schedule, and leaves it active for inspection.
- Dependencies/integration: uses low-level C API objects like `lttng_session_descriptor`, `lttng_handle`, `lttng_channel`, and rotation schedule APIs; TAP is used for a single assertion.
- Risks/study notes: the session deliberately has no event rules, so consumed size should stay flat; the test is about visibility, not schedule firing. It assumes a clean daemon state and bails if triggers already exist.
