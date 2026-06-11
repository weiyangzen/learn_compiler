# Research: sources/systemtap/testsuite/systemtap.syscall/pread.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/pread.c`
Purpose: exercises `pread`/`pread64` decoding with normal, invalid-fd, bad-pointer, negative-size, and extreme-offset cases. Configuration macros force large-file and older glibc compatibility modes (`_FILE_OFFSET_BITS 64`, `_LARGEFILE64_SOURCE`, `_ISOC99_SOURCE`).  
Dependencies/integration: regular file setup via `open`/`write`/`close`, plus `mlockall` to reduce paging noise in tracing. Risks/study notes: `loff_t res`, `buf1/2/3`, and string macros are unused test scaffolding; offset formatting and `size_t` sign-extension are the main ABI details under test.
