# Research: sources/perfetto/src/tracing/virtual_destructors.cc

Source group: `group-007560-310db60e814e`
Grouped report: `Docs/researches/groups/group-007560-310db60e814e_research.md`

## `sources/perfetto/src/tracing/virtual_destructors.cc`
Central TU for pure-virtual destructor definitions in the public tracing target, plus a specialized `TracingTLS` destructor. The critical behavior is setting `is_in_trace_point = true` during TLS teardown to prevent trace re-entry from destructor-triggered flush/unregister work on thread exit.
