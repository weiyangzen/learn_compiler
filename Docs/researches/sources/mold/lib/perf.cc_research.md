# Research: sources/mold/lib/perf.cc

Source group: `group-007377-dae9a9663905`
Grouped report: `Docs/researches/groups/group-007377-dae9a9663905_research.md`

## `sources/mold/lib/perf.cc`
- Purpose: implementation of statistics counters and nested timing records.
- Important symbols: `Counter::print`, `TimerRecord::stop`, `print_timer_records`, platform-specific `get_usage`.
- Dependencies/integration: uses TBB concurrent containers and OS-specific CPU usage APIs; paired with declarations in `lib.h`.
- Risks/study notes: parent-child timer relationships are partially reconstructed post hoc by interval containment, not only by explicit parent pointers, so overlapping scopes matter.
