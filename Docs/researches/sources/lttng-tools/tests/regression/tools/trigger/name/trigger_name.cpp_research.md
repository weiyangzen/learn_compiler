# Research: sources/lttng-tools/tests/regression/tools/trigger/name/trigger_name.cpp

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/tools/trigger/name/trigger_name.cpp`
- Purpose: exercises trigger naming semantics: anonymous, explicit-name, automatic-name, duplicate registration, and unregistration using either original or listed trigger instances.
- Important symbols: `create_trigger()` builds a generic notify trigger on session-consumed-size; `unregister_all_triggers()` and `get_registered_triggers_count()` provide cleanup/state assertions; the test matrix is driven by `test_functions[]` over both unregistration modes.
- Dependencies/integration: built on `lttng_trigger`, `lttng_condition_session_consumed_size_*`, `lttng_action_notify_create()`, and trigger list APIs; `common/macros.hpp` provides `ARRAY_SIZE` and assertions.
- Risks/study notes: there is a likely test bug in `double_register_automatic_name_trigger()`: the second registration stores into `ret` but the `ok()` checks `ret_code`, so that assertion may not validate the intended call result. The file also assumes no pre-existing triggers and uses daemon-global state.
