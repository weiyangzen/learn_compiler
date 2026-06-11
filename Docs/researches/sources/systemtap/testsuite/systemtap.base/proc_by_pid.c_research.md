# Research: sources/systemtap/testsuite/systemtap.base/proc_by_pid.c

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/proc_by_pid.c`
- Sleep-and-probe fixture with simple call chain and labeled statement.
- Important symbols: `first_function`, `second_function`, `exit_probe_function`, probes `proc_by_pid:main_start/main_end`, label `marker_here`.
- Integration role: attachable long-lived process target for PID-specific process probe tests.
- Study note: initial `sleep(30)` creates setup time before markers fire.
