# Research: sources/perfetto/src/profiling/perf/event_config_unittest.cc

Source group: `group-007490-2d67b135d585`
Grouped report: `Docs/researches/groups/group-007490-2d67b135d585_research.md`

## `sources/perfetto/src/profiling/perf/event_config_unittest.cc`
- Purpose: validates config parsing, defaults, legacy compatibility, timebase/follower selection, counter polling, unwind-mode handling, target filtering, tracepoint resolution, and event modifiers.
- Important symbols/config: helper `CreateEventConfig`, tests spanning ring-buffer validation, frequency/period selection, polling mode, callstack modes, clock ids, grouped mixed-type followers, raw-event rejection, and modifiers.
- Dependencies/integration: uses generated config protos and gtest.
- Risks/study notes: these tests are the clearest spec for compatibility behavior, especially around legacy `all_cpus`, default user-frame unwinding, and `UNWIND_KERNEL_FRAME_POINTER`.
