# Research: sources/lttng-tools/src/common/compat/tid.hpp

Source group: `group-007328-aada53eb3ccf`
Grouped report: `Docs/researches/groups/group-007328-aada53eb3ccf_research.md`

## `sources/lttng-tools/src/common/compat/tid.hpp`
- Purpose: portable thread-id getter.
- Important symbols: `lttng_gettid()`, Linux `syscall(__NR_gettid)` path, `getpid()` fallback.
- Dependencies/integration: used by logging/tracing/thread bookkeeping that wants kernel TID when available.
- Risks/study notes: fallback collapses TID to PID on unsupported systems, so callers must not assume uniqueness among threads there.
