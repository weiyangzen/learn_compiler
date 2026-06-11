# Research: sources/perfetto/src/tools/busy_threads/busy_threads.cc

Source group: `group-007496-f16eb8dd96e7`
Grouped report: `Docs/researches/groups/group-007496-f16eb8dd96e7_research.md`

## `sources/perfetto/src/tools/busy_threads/busy_threads.cc`
Purpose: CLI tool spawning threads that alternate busy-wait and sleep phases, optionally daemonizing and renaming threads. Important symbols are `BusyWait`, `SetRandomThreadName`, `BusyThreadsMain`, and long options `--threads`, `--period_us`, `--duty_cycle`, `--background`, `--thread_names`; integration role is generating controllable scheduler/CPU activity for Perfetto testing; risks/study notes: detached threads run forever, `rand()`-based names are unseeded/shared, and the `/dev/null` redirection path only handles the background child.
