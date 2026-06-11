# Research: sources/sysprof/src/libsysprof-capture/sysprof-clock.c

Source group: `group-007632-1b9801b92815`
Grouped report: `Docs/researches/groups/group-007632-1b9801b92815_research.md`

## `sources/sysprof/src/libsysprof-capture/sysprof-clock.c`
- Purpose: initializes the process-wide clock source used for capture timestamps.
- Important symbols/configuration: global `int sysprof_clock = -1;`, `sysprof_clock_init()`, preferred clock order (`CLOCK_MONOTONIC`, Linux raw/coarse variants, then realtime; `_CLOCK_MONOTONIC` on Apple).
- Dependencies/integration: used indirectly by `SYSPROF_CAPTURE_CURRENT_TIME` and explicitly by writer/collector setup.
- Risks/study notes: initialization is lazy and unsynchronized; multiple threads could race, though all successful outcomes are effectively equivalent integer clock IDs. If no listed clock works, the code aborts via `sysprof_assert_not_reached()`.
