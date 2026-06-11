# Research: sources/systemtap/testsuite/systemtap.base/proc_fork_exec.c

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/proc_fork_exec.c`
- Fork/exec fixture that spawns a child, execs a provided path there, and waits in the parent.
- Integration role: target for fork+exec event sequencing tests.
- Study note: parent returns child exit status when normal.
