# Research: sources/lttng-tools/src/common/compat/time.hpp

Source group: `group-007328-aada53eb3ccf`
Grouped report: `Docs/researches/groups/group-007328-aada53eb3ccf_research.md`

## `sources/lttng-tools/src/common/compat/time.hpp`
- Purpose: portable `clock_gettime` wrapper, especially for older macOS.
- Important symbols: Apple-only typedefs/macros, `lttng_clock_gettime()`, Mach clock service usage, fallback direct `clock_gettime`.
- Dependencies/integration: timekeeping code can call `lttng_clock_gettime` uniformly.
- Risks/study notes: Apple branch maps `CLOCK_REALTIME`/`CLOCK_MONOTONIC` to Mach clock ids and rejects others with `EINVAL`; resource cleanup via `mach_port_deallocate` matters.
