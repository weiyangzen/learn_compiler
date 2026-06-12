# Research: sources/valgrind/none/tests/linux/clonev.c

## Purpose
This test exercises Linux `clone()` with `CLONE_VFORK | CLONE_VM | SIGCHLD` and a manually mapped stack. It is based on a bug reference in the comment and checks that parent/child sequencing, stack guards, and wait handling work under Valgrind.

## Important APIs/data structures
Key APIs are `sysconf()`, `mmap()`, `mprotect()`, `clone()`, `waitpid()`, `_Exit()`, and low-level `write()`. The child stack is an anonymous `MAP_GROWSDOWN` mapping surrounded by `PROT_NONE` guard pages. `fork_routine()` is the clone child entry point.

## Control flow
`main()` computes page and minimum stack sizes, maps a stack-plus-guard region, protects the lower and upper guard pages, sets the child stack pointer to the top of the usable stack, writes a parent marker, and calls `clone()`. The child writes `fork_routine` and exits. The parent writes an after-clone marker and waits, retrying on `EINTR`.

## Dependencies
The file requires GNU/Linux APIs enabled by `_GNU_SOURCE`, including `clone()` and `CLONE_*` flags. It also depends on working anonymous mappings and signal-style child reaping through `waitpid()`.

## Integration points
The test integrates with Valgrind's clone/vfork emulation, stack registration, guard-page handling, and scheduling around shared address spaces. The write calls produce deterministic ordering clues for the harness.

## Risks
Stack sizing and `MAP_GROWSDOWN` behavior can be architecture-sensitive. A failure may appear as `mmap`, `mprotect`, `clone`, or `waitpid` error output rather than an assertion.

## Test/build signals
Build requires Linux headers with `clone()`. Runtime success prints the parent and child markers and exits after `waitpid()` observes the cloned child.
