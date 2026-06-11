# Research: sources/systemtap/testsuite/systemtap.syscall/shmget.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/shmget.c`
Purpose: SysV shared-memory creation/control coverage for `shmget` and `shmctl`, including invalid sizes/flags/ids and cleanup. Important symbols are the same 64K-ish size rationale and `IPC_CREAT|IPC_EXCL|0600`.  
Dependencies/integration: uses `ftok` and explicit `IPC_RMID`. Risks/study notes: the file documents that compat `shmctl` negative-pointer testing can segfault, so only safe variants are kept.
