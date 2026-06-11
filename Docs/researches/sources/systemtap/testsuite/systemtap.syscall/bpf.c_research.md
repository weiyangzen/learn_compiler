# Research: sources/systemtap/testsuite/systemtap.syscall/bpf.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/bpf.c`
Tiny `bpf(2)` coverage gated by `__NR_bpf`. It creates a simple hash map via `union bpf_attr`, then tests invalid command, bad attr pointer, and huge size cases; expected output also tolerates `ni_syscall` when unsupported. Study notes: this file is about decoding `BPF_MAP_CREATE` command names and mixed support levels across kernels.
