# Research: sources/systemtap/testsuite/systemtap.syscall/mempolicy.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/mempolicy.c`
Coverage for `get_mempolicy` and `set_mempolicy` using local syscall wrappers, avoiding libnuma dependency. It checks one nominal query/set path and then invalid mode, mask pointer, `maxnode`, and flags combinations, with `ni_syscall` accepted on unsupported kernels. Study notes: this file is mostly about MPOL flag/name rendering and 64-bit scalar formatting.
