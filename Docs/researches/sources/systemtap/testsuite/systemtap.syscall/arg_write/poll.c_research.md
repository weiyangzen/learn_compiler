# Research: sources/systemtap/testsuite/systemtap.syscall/arg_write/poll.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/arg_write/poll.c`
Similar to `arg_write/dir.c`, but for epoll/poll APIs. Wrapper helpers perturb fd, pointer, timeout, and signal-mask arguments before the syscall boundary, and the expected stap output reflects the post-adjustment values. Study this as an argument-rewrite test: its point is proving SystemTap records actual register/syscall inputs, not high-level wrapper call expressions.
