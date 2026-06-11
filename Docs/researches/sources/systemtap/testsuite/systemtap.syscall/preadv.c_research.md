# Research: sources/systemtap/testsuite/systemtap.syscall/preadv.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/preadv.c`
Purpose: coverage for `preadv` and raw-syscall `preadv2`, including iovec edge cases, bad offsets, bad flags, and directory reads. Important symbols are `__NR_preadv`, `__NR_preadv2`, `RWF_HIPRI`, and the `LO_HI_LONG` macro that splits 64-bit offsets for syscall ABI portability.  
Dependencies/integration: uses `syscall()` instead of libc for `preadv2`, and `staptest` patterns tolerate arch differences such as `EFAULT` vs `0` on compat ABIs. Risks/study notes: the offset-splitting macro is binary-tooling relevant, and the test explicitly codifies that some kernels or compat paths behave differently for invalid `iov_base`.
