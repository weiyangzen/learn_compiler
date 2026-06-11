# Research: sources/perfetto/src/shared_lib/thread_utils.cc

Source group: `group-007496-f16eb8dd96e7`
Grouped report: `Docs/researches/groups/group-007496-f16eb8dd96e7_research.md`

## `sources/perfetto/src/shared_lib/thread_utils.cc`
Purpose: tiny ABI bridge exposing Perfetto thread id retrieval to the shared library. The only symbol is `PerfettoGetThreadIdImpl`, delegating to `perfetto::base::GetThreadId`; integration role is C ABI compatibility glue; study note: behavior is entirely inherited from `base/thread_utils.h`.
