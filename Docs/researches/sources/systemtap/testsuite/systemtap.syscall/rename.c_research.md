# Research: sources/systemtap/testsuite/systemtap.syscall/rename.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/rename.c`
Purpose: broad coverage for `rename`, `renameat`, and raw-syscall `renameat2`, including normal renames, cross-type errors, non-empty dirs, subtree renames, bad pointers, and flag decoding. Important symbols are `GLIBC_SUPPORT`, `SYS_renameat2`, and flags like `RENAME_NOREPLACE`/`RENAME_EXCHANGE`.  
Dependencies/integration: builds a small directory/file fixture and accepts `ni_syscall` on kernels lacking `renameat2`. Risks/study notes: this is a good study file for libc-vs-syscall fallback behavior and for filesystem-dependent semantics around `RENAME_EXCHANGE`.
