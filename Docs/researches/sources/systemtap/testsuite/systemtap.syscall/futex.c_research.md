# Research: sources/systemtap/testsuite/systemtap.syscall/futex.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/futex.c`
Rich futex ABI coverage via raw `SYS_futex`. It uses shared anonymous memory and a real parent/child wait/wake sequence for one successful `FUTEX_WAKE`, then runs a broad matrix across `FUTEX_WAIT`, `CMP_REQUEUE`, `WAKE_BITSET`, `WAKE_OP`, and others with bad pointers and op-specific argument forms. Study notes: this file is valuable because futex argument semantics change with `op`, and the tracer must decode those variants correctly.
