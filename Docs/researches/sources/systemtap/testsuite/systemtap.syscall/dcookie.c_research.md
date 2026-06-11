# Research: sources/systemtap/testsuite/systemtap.syscall/dcookie.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/dcookie.c`
Covers `lookup_dcookie`, including architecture-specific splitting of 64-bit `cookie_t` into syscall arguments on some ABIs. It issues only failing cases, because the syscall is niche and typically unavailable for ordinary users. Integration role is mainly ABI marshalling validation; the wrapper logic is the interesting part.
