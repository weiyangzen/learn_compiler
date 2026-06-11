# Research: sources/systemtap/testsuite/systemtap.syscall/process_vm.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/process_vm.c`
Purpose: tests `process_vm_readv` and `process_vm_writev` by forking a child with a live global buffer and then performing cross-process memory transfers. Important symbols are `child_buffer`, `local`/`remote` iovecs, and the glibc-version gate `__GLIBC_PREREQ(2, 15)`.  
Dependencies/integration: relies on `fork`, `alarm`, `sleep`, `kill`, and `waitpid`; it validates both successful transfer sizes and argument rendering for invalid pid/iovec/count/flags cases. Risks/study notes: this is stateful and timing-sensitive, and global-variable addressing across processes is the core integration trick.
