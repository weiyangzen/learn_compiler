# Research: sources/sysprof/src/libsysprof-capture/sysprof-clock.h

Source group: `group-007632-1b9801b92815`
Grouped report: `Docs/researches/groups/group-007632-1b9801b92815_research.md`

## `sources/sysprof/src/libsysprof-capture/sysprof-clock.h`
- Purpose: public timestamp/clock declarations and inline helpers.
- Important symbols/configuration: `SysprofClock`, `SysprofTimeStamp`, `SysprofTimeStampDiff`, typo-compat alias `SysprofTimeSysprofan`, `SYSPROF_NSEC_PER_SEC`, inline `sysprof_clock_get_current_time()` and `sysprof_clock_get_relative_time()`.
- Dependencies/integration: exported through `sysprof-capture.h`; every writer/collector timestamp path depends on these helpers.
- Risks/study notes: `SysprofTimeStampDiff` is `int32_t`, so `sysprof_clock_get_relative_time()` can overflow very quickly for nanosecond deltas; the comment admits this is a speed-over-correctness tradeoff. If `sysprof_clock_init()` was not called, the inline path falls back to plain monotonic clock rather than the best available probed clock.
