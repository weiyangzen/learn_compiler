# Research: sources/systemtap/testsuite/systemtap.syscall/clone.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/clone.c`
Coverage for `clone`/`clone2` plus `wait4`, with architecture-specific raw-syscall argument ordering handled by `__clone`. It first creates real child processes via `clone` or `clone2`, then runs invalid-flag and bad-pointer cases that should fail without leaking children. Integration role is both normal/failing fork-like tracing and ABI-order verification; study the detailed comments explaining why `clone` is architecture-fragmented.
