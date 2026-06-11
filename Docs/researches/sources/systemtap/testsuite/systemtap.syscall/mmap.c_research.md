# Research: sources/systemtap/testsuite/systemtap.syscall/mmap.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/mmap.c`
One of the broadest memory-management fixtures: covers `mmap`, `munmap`, `msync`, `mlock`, `mlock2`, `mlockall`, `munlock`, `munlockall`, `mprotect`, and `mremap`. It creates real file and anonymous mappings, varies offsets/page sizes/flags, and explores numerous bad-pointer, huge-length, and exotic flag cases (`MAP_HUGETLB`, `MAP_STACK`, `MAP_32BIT`, `MLOCK_ONFAULT`, etc.). Integration role is syscall/tapset coverage for dense flag sets and 64-bit args; study notes are the many architecture/glibc exceptions documented inline.
