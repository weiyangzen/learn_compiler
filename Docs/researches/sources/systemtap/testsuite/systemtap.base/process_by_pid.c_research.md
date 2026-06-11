# Research: sources/systemtap/testsuite/systemtap.base/process_by_pid.c

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/process_by_pid.c`
- Infinite-loop PID attach target with a sleep helper and an SDT marker inside the loop.
- Important symbols: `sleeper`, label `marker_here`, probe `tmp_test_file:while_start`.
- Integration role: long-lived process for repeated PID-based probing.
- Study note: dead `goto marker_here` suppresses unused-label warnings.
