# Research: sources/systemtap/testsuite/systemtap.syscall/select.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/select.c`
Purpose: covers both libc `select` and kernel `pselect6/pselect7` behavior, with many invalid fdset/timeout cases and glibc-version guards around crashing wrapper paths. Important symbols are `fd_set rfds`, `struct timeval tv`, `struct timespec tim`, and `sigset_t sigs`.  
Dependencies/integration: on some architectures the observable syscall is really `pselect6`; the `staptest` regexes accept both. Risks/study notes: this file is mostly about wrapper/kernel translation and timeout formatting, not readiness semantics.
