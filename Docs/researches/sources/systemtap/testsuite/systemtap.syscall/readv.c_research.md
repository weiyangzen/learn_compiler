# Research: sources/systemtap/testsuite/systemtap.syscall/readv.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/readv.c`
Purpose: basic `readv` decoder test with normal reads, invalid lengths, invalid buffers, bad fd, bad `iovcnt`, and directory `EISDIR`. Important symbols are the three-entry `rd_iovec` and `mlockall`.  
Dependencies/integration: creates a file filled with `'B'`, reopens it readonly, then issues calls against both file and directory descriptors. Risks/study notes: the test explicitly encodes compat-ABI variation for invalid `iov_base`, which matters when validating trace expectations across architectures.
