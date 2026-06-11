# Research: sources/systemtap/testsuite/systemtap.syscall/copy_file_range.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/copy_file_range.c`
Feature-gated coverage for `copy_file_range`, with a local wrapper for pre-glibc-2.27 environments. It creates input/output files, performs a successful copy, then tests invalid fds, invalid offset pointers, huge lengths, and nonzero flags. Study notes: important here is correct rendering of 64-bit `loff_t` and the wrapper split between libc and raw syscall.
