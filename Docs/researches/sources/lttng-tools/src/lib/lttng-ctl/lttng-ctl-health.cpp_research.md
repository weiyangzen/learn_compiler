# Research: sources/lttng-tools/src/lib/lttng-ctl/lttng-ctl-health.cpp

Source group: `group-007339-b91b83964f3e`
Grouped report: `Docs/researches/groups/group-007339-b91b83964f3e_research.md`

## `sources/lttng-tools/src/lib/lttng-ctl/lttng-ctl-health.cpp`
- Purpose: health-query client for sessiond, consumerd, and relayd health sockets.
- Key symbols: `lttng_health` stores component type, bitmask state, per-thread status array, socket path, and consumerd subtype; `set_health_socket_path()` resolves socket names from defaults and run directory; `lttng_health_query()` sends `HEALTH_CMD_CHECK`, reads bitmask reply, and updates thread states; `lttng_health_thread_name()` maps indexes to human-readable thread labels.
- Dependencies/integration: depends on component-specific health enums from `bin/.../health-*.hpp`, run-directory helpers, defaults, and simple Unix-socket send/recv.
- Risks/study notes: initial state is “all bits in error”; relayd path must be provided externally instead of derived; name mapping uses exhaustive `switch` + `abort()`, so enum drift is fatal in debug/runtime.
