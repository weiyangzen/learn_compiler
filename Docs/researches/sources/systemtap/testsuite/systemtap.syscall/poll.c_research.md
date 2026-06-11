# Research: sources/systemtap/testsuite/systemtap.syscall/poll.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/poll.c`
Baseline epoll/poll fixture using direct libc/raw wrappers rather than rewritten args. It covers `epoll_create{,1}`, `epoll_ctl`, `epoll_wait`, `epoll_pwait`, `poll`, and `ppoll`, with architecture-specific expectations where libc routes `poll` through `ppoll` or `epoll_wait` through `epoll_pwait`. Integration role is broad readiness-syscall flag/timeout/sigmask formatting.
