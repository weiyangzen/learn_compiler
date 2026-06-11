# Research: sources/systemtap/testsuite/systemtap.syscall/sync_file_range.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/sync_file_range.c`
Purpose: tests `sync_file_range` argument rendering for valid range sync and malformed fd/offset/nbytes/flags. Important symbols are `SYNC_FILE_RANGE_WRITE`, `WAIT_BEFORE`, `WAIT_AFTER`, and a sparse-ish file created by `lseek`.  
Dependencies/integration: uses a file with two written regions to make a nontrivial byte range. Risks/study notes: this is about 64-bit offset/count decoding and flag pretty-printing.
