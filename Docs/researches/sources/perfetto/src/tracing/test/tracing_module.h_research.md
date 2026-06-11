# Research: sources/perfetto/src/tracing/test/tracing_module.h

Source group: `group-007560-310db60e814e`
Grouped report: `Docs/researches/groups/group-007560-310db60e814e_research.md`

## `sources/perfetto/src/tracing/test/tracing_module.h`
Public header for the tracing test module, intentionally avoiding non-client API includes. It declares category initialization, session observer hooks, event emitters, incremental-state access, and code-size probe functions; this is the API used by tests validating SDK-facing track-event behavior.
