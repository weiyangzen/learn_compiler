# Research: sources/systemtap/testsuite/systemtap.syscall/forkwait.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/forkwait.c`
Covers `fork`, `wait4`, `getpid`, `getppid`, and raw `gettid`. It allows libc to implement `fork` via `clone`/`clone2`, then uses a short-lived child so `wait4` has something to reap. Integration role is process-lifecycle tracing and syscall alias recognition.
