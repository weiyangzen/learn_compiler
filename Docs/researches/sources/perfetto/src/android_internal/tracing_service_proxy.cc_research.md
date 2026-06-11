# Research: sources/perfetto/src/android_internal/tracing_service_proxy.cc

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_internal/tracing_service_proxy.cc`
Bridges to Android framework tracing proxy service `"tracing.proxy"`. `NotifyTraceSessionEnded` calls `notifyTraceSessionEnded`; `ReportTrace` wraps an owned fd in `unique_fd` then `ParcelFileDescriptor`, packages `TraceReportParams`, and logs binder errors with `__android_log_print`. Integration role: handoff of produced traces into framework-managed reporting flows. Risk: both functions block on `waitForService`, which can stall callers.
