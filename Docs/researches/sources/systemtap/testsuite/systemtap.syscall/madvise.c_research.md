# Research: sources/systemtap/testsuite/systemtap.syscall/madvise.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/madvise.c`
Exercises many `madvise` advice constants on a real file mapping. It writes a 40 KB temp file, `mmap`s it, tests invalid pointer/size/advice, then walks through common and less common flags like `MADV_FREE`, `HWPOISON`, `MERGEABLE`, `HUGEPAGE`, `DONTDUMP`, etc., sometimes ignoring return values. Integration role is large enum-string coverage; risks include kernel log noise for poison/offline advice, explicitly documented.
