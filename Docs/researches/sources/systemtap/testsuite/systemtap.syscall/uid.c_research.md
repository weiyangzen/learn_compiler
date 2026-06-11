# Research: sources/systemtap/testsuite/systemtap.syscall/uid.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/uid.c`
Purpose: wide credential-syscall coverage for uid/gid getters, setters, fsuid/fsgid, and resuid/resgid families. Important symbols are the various `uid_t`/`gid_t` slots and the fact that `seteuid`/`setegid` are expected to appear as `setresuid`/`setresgid` in traces.  
Dependencies/integration: no environment setup; behavior depends heavily on privileges. Risks/study notes: tracer normalization across libc wrapper aliases is the central integration point.
