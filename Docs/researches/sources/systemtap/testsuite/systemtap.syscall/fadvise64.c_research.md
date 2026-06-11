# Research: sources/systemtap/testsuite/systemtap.syscall/fadvise64.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/fadvise64.c`
Covers both `posix_fadvise` and raw `fadvise64` variants, with a custom wrapper for the older syscall and powerpc argument splitting. It stresses large 64-bit offsets/lengths, invalid advice values, and bad fds so the tracer must format 64-bit integers correctly across 32/64-bit builds. Study notes: this is a good ABI-width test fixture.
