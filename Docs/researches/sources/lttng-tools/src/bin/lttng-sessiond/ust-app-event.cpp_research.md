# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-app-event.cpp

Source group: `group-007322-45801937d585`
Grouped report: `Docs/researches/groups/group-007322-45801937d585_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-app-event.cpp`
Implements per-app UST event creation/destruction, enable/disable, filter/exclusion conversion, and event-rule-to-UST-ABI translation. Important symbols are `create_ust_filter_bytecode_from_bytecode()`, `create_ust_exclusion_from_exclusion()`, `set_ust_object_filter/exclusions()`, `make_ust_abi_event_from_event_rule()`, `create_ust_event()`, and `app_event::create/find_by_config/enable/disable`; dependencies include event-rule APIs, bytecode helpers, app command socket, and agent-domain special casing via `event_get_default_agent_ust_name()`. Integration role: translates session configuration rules into concrete tracer-side event objects. Risks/study notes: object release still uses raw `lttng_ust_ctl_release_object()` in the destructor instead of the wrapper; name length overflow throws; agent-domain rules piggyback on default UST event names with real filtering carried elsewhere.
