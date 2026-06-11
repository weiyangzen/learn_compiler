# Research: sources/systemtap/testsuite/systemtap.syscall/prlimit.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/prlimit.c`
Purpose: isolated `prlimit64` test because `_FILE_OFFSET_BITS=64` causes glibc to rewrite `getrlimit`/`setrlimit` calls to `prlimit64`. Important configuration is `__GLIBC_PREREQ(2, 13)` gating libc support.  
Dependencies/integration: uses `struct rlimit` round-trip on `RLIMIT_CPU` and then invalid pid/resource/pointer cases to validate decoder output. Risks/study notes: this is as much a libc ABI test as a kernel syscall test; negative resource `-1` is expected to print as `RLIM_INFINITY`.
