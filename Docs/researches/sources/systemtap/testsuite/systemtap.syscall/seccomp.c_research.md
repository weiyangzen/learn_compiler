# Research: sources/systemtap/testsuite/systemtap.syscall/seccomp.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/seccomp.c`
Purpose: raw `seccomp` syscall coverage, with a minimal allow-all BPF program for `SECCOMP_SET_MODE_FILTER`. Important symbols are `struct sock_filter filter[]`, `struct sock_fprog prog`, fallback definition of `SECCOMP_SET_MODE_FILTER`, and the `__seccomp` wrapper.  
Dependencies/integration: depends on Linux seccomp/filter/audit headers, not libc wrappers; may hit `ni_syscall` on unsupported kernels. Risks/study notes: installing a filter is stateful, but this filter permits everything, minimizing interference while still testing argument decoding.
