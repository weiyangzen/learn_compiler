# Research: sources/perfetto/src/android_internal/tracing_service_proxy.h

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_internal/tracing_service_proxy.h`
Declares exported `NotifyTraceSessionEnded` and `ReportTrace`. This header is the C ABI consumed by code that cannot include framework tracing AIDL/binder headers. Study note: ownership transfer of `owned_trace_fd` is part of the API contract.
