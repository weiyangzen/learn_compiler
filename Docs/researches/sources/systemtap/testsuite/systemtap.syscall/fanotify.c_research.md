# Research: sources/systemtap/testsuite/systemtap.syscall/fanotify.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/fanotify.c`
Covers `fanotify_init` and `fanotify_mark` when glibc >= 2.13. It creates a real file, sets a mark, mutates the file to generate events, reads the event buffer, then explores invalid flags/fds/path pointers; comments note root/CAP_SYS_ADMIN requirements. Risks are privilege dependence and fanotify support variability, but that is part of the expected surface.
