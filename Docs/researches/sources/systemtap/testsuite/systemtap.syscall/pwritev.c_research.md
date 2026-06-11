# Research: sources/systemtap/testsuite/systemtap.syscall/pwritev.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/pwritev.c`
Purpose: vector-write coverage for `pwritev` and raw `pwritev2`, including invalid `iov_len`, invalid vector count, zero-count success, offset formatting, and flags rendering. Important symbols are `__pwritev2`, `LO_HI_LONG`, and `RWF_HIPRI`.  
Dependencies/integration: direct syscall path bypasses glibc for `pwritev2`, ensuring the tracer sees the intended ABI. Risks/study notes: like `preadv.c`, compat/flag decoding is the main study area, not data verification.
