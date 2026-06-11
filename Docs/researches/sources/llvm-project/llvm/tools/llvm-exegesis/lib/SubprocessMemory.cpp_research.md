# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/SubprocessMemory.cpp

Source group: `group-007203-28c94fbe98dd`
Grouped report: `Docs/researches/groups/group-007203-28c94fbe98dd_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/SubprocessMemory.cpp`
- Purpose: Linux-only shared-memory support for subprocess benchmarking with annotated memory definitions and auxiliary control memory.
- Important symbols: `getCurrentTID()`, `initializeSubprocessMemory()`, `addMemoryDefinition()`, `setupAuxiliaryMemoryInSubprocess()`, destructor unlinking all recorded SHM names.
- Dependencies: uses POSIX shared memory (`shm_open`, `ftruncate`, `mmap`, `munmap`, `shm_unlink`), exegesis `MemoryValue`, and Linux syscall/TID details.
- Integration role: supports snippet annotations like `MEM-DEF`/`MEM-MAP` by creating parent-owned shared memory and passing file descriptors to the subprocess through an auxiliary page.
- Risks: only compiled for Linux, with Android excluded from the full implementation; `mmap` result checking in `setupAuxiliaryMemoryInSubprocess()` compares casted pointer to `-1` instead of `MAP_FAILED`; memory-definition filling assumes raw APInt storage layout is acceptable bytewise.
- Study notes: naming includes PID/TID to avoid collisions during parallel test runs, especially under `llvm-lit`.
