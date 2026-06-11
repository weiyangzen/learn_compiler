# Research: sources/perfetto/src/base/periodic_task_unittest.cc

Source group: `group-007484-1a5c652074d4`
Grouped report: `Docs/researches/groups/group-007484-1a5c652074d4_research.md`

## `sources/perfetto/src/base/periodic_task_unittest.cc`
- Purpose: tests both delayed-task and timerfd-backed modes, reset/restart semantics, destruction safety, fallback behavior, and immediate-start option.
- Important symbols: `PeriodicTaskTest` cases around callback counts and checkpoints.
- Dependencies: `TestTaskRunner`, optional `dup2` and `/dev/null` on Linux/Android.
- Integration role: verifies that lifecycle guards (`generation_`, weak pointers) prevent duplicate callbacks after reset/destroy/restart.
- Risks/coverage gaps: timerfd behavior is emulated partly by sleeping; timing-sensitive tests may depend on environment speed.
- Study notes: fallback test intentionally corrupts timerfd by replacing it with `/dev/null`, forcing the read path to downgrade to delayed-task mode.
