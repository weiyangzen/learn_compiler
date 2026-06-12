# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/riscv32/pthreaddef.h

## Purpose
Captures riscv32 pthread ABI constants such as stack alignment, minimum remaining stack, TCB alignment, current-frame access, and inline thread-exit syscall behavior.

## Important APIs/data structures
Key macros/constants: `STACK_ALIGN`, `MINIMAL_REST_STACK`, `TCB_ALIGNMENT`, `CURRENT_STACK_FRAME`, `__exit_thread_inline`.

## Control flow
The file is compile-time control data: constants are read by stack allocation, TCB layout, and thread startup/exit code; `__exit_thread_inline` expands into the architecture syscall sequence.

## Dependencies
Local includes/dependencies: none directly visible.

## Integration points
Integrated by stack allocation, TCB setup, cancellation/thread-exit paths, and architecture makefile selection.

## Risks
ABI and memory-ordering assumptions are architecture-sensitive; small layout or barrier changes can silently break thread startup or synchronization.

## Test/build signals
Build signal is successful preprocessing/compilation of this 33-line file in the relevant NPTL configuration; targeted runtime coverage depends on the caller subsystem described above.
