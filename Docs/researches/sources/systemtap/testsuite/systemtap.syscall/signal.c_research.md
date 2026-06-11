# Research: sources/systemtap/testsuite/systemtap.syscall/signal.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/signal.c`
Purpose: legacy non-RT signal syscall coverage for `signal`, `sigprocmask`, `sigaction`, `tgkill`, `tkill`, `sigpending`, and old `sigsuspend`, all via direct syscalls to avoid glibc rewriting. Important symbols are many `SYS_*` wrappers, the `CONFIG_OLD_SIGSUSPEND3` arch switch, and handler `sig_act_handler`.  
Dependencies/integration: mixes direct syscalls with libc `alarm`; powerpc64-specific `ni_syscall` expectations are embedded. Risks/study notes: this file is a strong reference for how old signal ABIs differ from `rt_*` forms and why wrapper bypass is required.
