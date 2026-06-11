# Research: sources/perfetto/include/perfetto/public/tracing_session.h

Source group: `group-007465-f0e78582ac54`
Grouped report: `Docs/researches/groups/group-007465-f0e78582ac54_research.md`

## `sources/perfetto/include/perfetto/public/tracing_session.h`
Small public C helper that dispatches `PerfettoTracingSessionCreate` to backend-specific constructors based on `PerfettoBackendTypes`. It depends on `backend_type.h`, `tracing_session_abi.h`, and compiler macros; integration role is a convenience factory over the C ABI. The main behavioral note is that only `PERFETTO_BACKEND_IN_PROCESS` and `PERFETTO_BACKEND_SYSTEM` are recognized here; any other bit-pattern returns `PERFETTO_NULL`, so callers must handle unsupported/multi-bit cases.
