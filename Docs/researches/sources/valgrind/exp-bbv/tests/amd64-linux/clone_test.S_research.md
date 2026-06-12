# Research: sources/valgrind/exp-bbv/tests/amd64-linux/clone_test.S

## Purpose
This freestanding amd64 assembly test validates exp-bbv behavior with clone-created threads and per-thread instruction totals. It creates a second thread with the Linux `clone` syscall and gives each thread distinct loop counts.

## Important APIs/data structures
The file defines `_start`, labels for `clone`, `thread1`, `thread2`, `exit`, and `actual_exit`, and a BSS `new_stack` buffer. It uses Linux syscalls directly: `clone` syscall number 56 and `exit` syscall number 60.

## Control flow
The initial thread runs a small loop, invokes `clone` with thread/shared-memory/shared-files flags and `new_stack+4096`, then branches based on the syscall return value. The parent executes a roughly 1-million-instruction path, the child executes a roughly 2-million-instruction path, and both run an additional exit loop before issuing `exit`.

## Dependencies
The program depends on the amd64 Linux syscall ABI, absolute addressing accepted by the test link mode, and Valgrind's handling of raw clone threads. It is built without libc or normal startup files.

## Integration points
The corresponding `.vgtest` and expected files use this executable to check that exp-bbv opens/writes per-thread BBV summaries correctly and tracks thread-specific instruction counts.

## Risks
Raw `clone` flags are subtle and kernel/Valgrind expectations can change. The child stack is a fixed 4096-byte BSS buffer. Instruction-count comments rely on exact assembly emission and Valgrind translation behavior, so assembler/linker changes can perturb expected totals.

## Test/build signals
Expected output should show separate thread summaries with different total instruction counts and thread-specific trace files. A failure may appear as missing child-thread output, incorrect interval totals, clone failure, or abnormal exit.
