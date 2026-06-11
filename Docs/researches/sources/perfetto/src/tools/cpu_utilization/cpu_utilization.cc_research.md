# Research: sources/perfetto/src/tools/cpu_utilization/cpu_utilization.cc

Source group: `group-007496-f16eb8dd96e7`
Grouped report: `Docs/researches/groups/group-007496-f16eb8dd96e7_research.md`

## `sources/perfetto/src/tools/cpu_utilization/cpu_utilization.cc`
Purpose: procfs-based tool that periodically reads `/proc/<pid>/stat` and prints user/kernel CPU utilization ratios relative to wall time. Important symbols are `ReadUtimeStime`, `ReadWallTimeMs`, and CLI options `--pid`, `--sleep-duration-us`, `--sleep-intervals`; integration role is coarse process-level utilization measurement for profiling/debugging; risks/study notes: parsing `/proc/<pid>/stat` with a simple `sscanf` is brittle, and integer tick-to-ms conversion loses precision.
