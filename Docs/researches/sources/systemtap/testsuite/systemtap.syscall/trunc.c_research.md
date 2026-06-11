# Research: sources/systemtap/testsuite/systemtap.syscall/trunc.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/trunc.c`
Purpose: covers `ftruncate`, `truncate`, and their large-file variants with normal, invalid-fd, invalid-path, negative-length, and large-64-bit-length cases. Important symbols are `_LARGEFILE64_SOURCE` and explicit `off64_t` constants.  
Dependencies/integration: creates a file, truncates via fd and path, then returns. Risks/study notes: this is mostly about length rendering across 32/64-bit ABIs.
