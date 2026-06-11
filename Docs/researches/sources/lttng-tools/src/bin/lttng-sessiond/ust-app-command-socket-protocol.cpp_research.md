# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-app-command-socket-protocol.cpp

Source group: `group-007322-45801937d585`
Grouped report: `Docs/researches/groups/group-007322-45801937d585_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-app-command-socket-protocol.cpp`
Wraps raw `lttng_ust_ctl_*` calls behind `app_command_socket::protocol_guard` methods with uniform error classification. Important logic is `throw_on_ust_ctl_error()`, which maps dead-app and timeout cases to `app_communication_error`, leaving other failures as `runtime_error`; methods cover session control, object lifecycle, event/context operations, channel/stream transport, notifier/counter setup, and tracer introspection. Integration role: serialized, exception-based protocol layer for all UST tracer commands. Study note: iteration helpers intentionally return `-LTTNG_UST_ERR_NOENT` directly so callers can detect end-of-stream.
