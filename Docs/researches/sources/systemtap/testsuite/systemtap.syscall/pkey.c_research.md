# Research: sources/systemtap/testsuite/systemtap.syscall/pkey.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/pkey.c`
Coverage for memory protection keys: `pkey_alloc`, `pkey_mprotect`, and `pkey_free`. It allocates a page, gets a pkey with `PKEY_DISABLE_ACCESS`, applies it, frees it, then explores invalid flags, lengths, protections, and pkey numbers. Study notes: useful for comparing `pkey_mprotect` formatting against ordinary `mprotect`.
