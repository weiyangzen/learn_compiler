# Research: sources/perfetto/include/perfetto/ext/base/rt_mutex.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/rt_mutex.h`
Purpose: chooses a priority-inheritance mutex implementation suitable for real-time threads. Important symbols/config: build-time mode selection macros, `internal::RtFutex`, `internal::RtPosixMutex`, and public alias `MaybeRtMutex`. Dependencies/integration: selection depends on OS and build flags; Android can use PI futexes, Linux/Apple can use `pthread` priority inheritance, otherwise it falls back to `std::mutex`. Risks/study: behavior and performance differ sharply by platform; RT futex path is low-level and TSAN-annotated, so this header is important when analyzing contention or RT latency.
