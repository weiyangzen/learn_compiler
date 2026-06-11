# Research: sources/systemtap/testsuite/systemtap.syscall/rt_signal.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/rt_signal.c`
Purpose: extensive real-time signal syscall coverage for `rt_sigprocmask`, `rt_sigaction`, `rt_sigpending`, `rt_sigqueueinfo`, `rt_tgsigqueueinfo`, `rt_sigsuspend`, and `rt_sigtimedwait`. Important symbols are custom wrappers, many signal-set manipulations, glibc/kernel-version guards, and explicit skips for known kernel or compat crashes.  
Dependencies/integration: uses `mlockall`, `alarm`, `sigaction`, and constructed `siginfo_t` values to generate meaningful traces. Risks/study notes: this file is highly architecture- and libc-sensitive; it doubles as documentation of unsafe test combinations on s390 and x86_64 compat.
