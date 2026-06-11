# Research: sources/systemtap/testsuite/systemtap.syscall/readdir.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/readdir.c`
Purpose: covers legacy `readdir`/`old_readdir` syscall tracing by calling `syscall(__NR_readdir)` directly when the syscall exists. Important symbols are `__NR_readdir`, `__readdir`, and the fallback `main` that returns 0 when unsupported.  
Dependencies/integration: opens `"."`, allocates a fixed buffer, and probes normal and invalid argument cases. Risks/study notes: this file explicitly acknowledges that on some platforms the syscall is absent or implemented as `ni_syscall`, so decoder output rather than semantic success is the target.
