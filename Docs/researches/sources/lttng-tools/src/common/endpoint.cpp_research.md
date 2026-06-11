# Research: sources/lttng-tools/src/common/endpoint.cpp

Source group: `group-007331-0fbf11b10e4a`
Grouped report: `Docs/researches/groups/group-007331-0fbf11b10e4a_research.md`

## `sources/lttng-tools/src/common/endpoint.cpp`
- Purpose: defines two global singleton `lttng_endpoint` objects for default session daemon notification and command endpoints.
- Important symbols: `lttng_session_daemon_notification_endpoint`, `lttng_session_daemon_command_endpoint`, backed by static instances with `LTTNG_ENDPOINT_TYPE_DEFAULT_SESSIOND_*`.
- Dependencies/integration/risks: this is simple global wiring for internal/public endpoint references; since pointers target translation-unit statics, identity is process-global and effectively immutable.
