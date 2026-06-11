# Research: sources/perfetto/src/tracing/test/platform_unittest.cc

Source group: `group-007560-310db60e814e`
Grouped report: `Docs/researches/groups/group-007560-310db60e814e_research.md`

## `sources/perfetto/src/tracing/test/platform_unittest.cc`
Unit test validating that `Platform` thread-local storage is truly per-thread and destroyed on thread exit. It uses a fake `TraceWriterBase` destructor as a sentinel inside `internal::TracingTLS`; this directly exercises the thread-exit/TLS-dtor contract that `virtual_destructors.cc` relies on.
