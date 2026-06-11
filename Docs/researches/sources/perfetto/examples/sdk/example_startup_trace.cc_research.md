# Research: sources/perfetto/examples/sdk/example_startup_trace.cc

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/examples/sdk/example_startup_trace.cc`
System-backend example for startup tracing: register a custom data source, call `SetupStartupTracingBlocking`, emit an event before the trace session starts, then run a normal session and emit another event. The key configuration is `kSystemBackend` and reuse of `GetTraceConfig()` for both startup and regular tracing. Integration role is to show pre-session buffering semantics; main risk is environmental, because it only works with a running `traced` service and system backend support.
