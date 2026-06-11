# Research: sources/systemtap/testsuite/systemtap.syscall/sigaltstack.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/sigaltstack.c`
Purpose: covers `sigaltstack` setup plus interaction with `rt_sigaction` and `rt_sigsuspend` using `SA_ONSTACK`. Important symbols are `GLIBC_SUPPORT`, allocated `stack_t ss`, and handler `sig_act_handler`.  
Dependencies/integration: sets a SIGALRM handler, arms an alarm, suspends until delivery, then tests bad pointers. Risks/study notes: demonstrates how alternate stack state shows up indirectly through signal-syscall traces.
