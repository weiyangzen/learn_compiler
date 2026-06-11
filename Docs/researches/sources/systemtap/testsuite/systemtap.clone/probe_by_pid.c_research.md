# Research: sources/systemtap/testsuite/systemtap.clone/probe_by_pid.c

Source group: `group-007668-07870da5c1fc`
Grouped report: `Docs/researches/groups/group-007668-07870da5c1fc_research.md`

## `sources/systemtap/testsuite/systemtap.clone/probe_by_pid.c`
- Purpose/integration: attach-by-PID target; after an initial one-second delay, it loops forever calling `test_function`, which itself calls `getpid()` and sleeps.
- Key points/risks/study: stable runtime and the pre-loop sleep are the key design points; this makes post-prologue placement easier and gives external tooling time to attach.
