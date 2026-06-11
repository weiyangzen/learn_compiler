# Research: sources/systemtap/testsuite/systemtap.syscall/vhangup.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/vhangup.c`
Purpose: forces `vhangup` to fail with `EPERM` by dropping `CAP_SYS_TTY_CONFIG` via raw `capget`/`capset` before calling it. Important symbols are `header`, `data`, `_LINUX_CAPABILITY_VERSION`, and capability bit twiddling.  
Dependencies/integration: uses kernel capability syscalls directly. Risks/study notes: this is one of the few tests that deliberately adjusts process capabilities to stabilize expected errno.
