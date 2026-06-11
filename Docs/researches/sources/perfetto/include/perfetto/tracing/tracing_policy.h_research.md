# Research: sources/perfetto/include/perfetto/tracing/tracing_policy.h

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/include/perfetto/tracing/tracing_policy.h`
Purpose: public extension point for policy checks around tracing consumer session creation.

- `TracingPolicy` is an exported abstract interface; all callbacks run on an internal Perfetto thread.
- `ShouldAllowConsumerSessionArgs` carries `BackendType` plus an async-capable `result_callback(bool)`.
- Integration role: lets embedders gate new consumer connections before a tracing session is created; comments cite Chrome enterprise policy as a use case.
- Dependencies are minimal: `std::function`, export macros, and `backend_type.h`.
- Risk/study note: callers must always invoke `result_callback`, potentially from another thread; the API intentionally allows async decisions, so missed callbacks would stall/abort session setup logic.
