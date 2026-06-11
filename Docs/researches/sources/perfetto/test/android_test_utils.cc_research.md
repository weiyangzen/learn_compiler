# Research: sources/perfetto/test/android_test_utils.cc

Source group: `group-007560-310db60e814e`
Grouped report: `Docs/researches/groups/group-007560-310db60e814e_research.md`

## `sources/perfetto/test/android_test_utils.cc`
Android test process/app orchestration helpers built around shell commands and task-runner polling. It checks build properties, finds/runs/stops apps with `pgrep`, `am start`, and `am force-stop`, and uses repeated delayed tasks to wait for desired process state; main risks are shell-command dependence, polling flakiness, and device-environment assumptions.
