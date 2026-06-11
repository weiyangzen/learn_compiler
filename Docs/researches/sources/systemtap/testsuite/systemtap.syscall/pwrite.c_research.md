# Research: sources/systemtap/testsuite/systemtap.syscall/pwrite.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/pwrite.c`
Purpose: mirrors `pread.c` for `pwrite`/`pwrite64`, focusing on buffer/size/offset formatting rather than file contents. Large-file feature macros and `mlockall` again stabilize libc/syscall selection and tracing.  
Dependencies/integration: creates a test file, performs valid and invalid writes, then closes. Risks/study notes: several locals are unused scaffolding; negative count is tested carefully because `size_t` prints as max unsigned.
