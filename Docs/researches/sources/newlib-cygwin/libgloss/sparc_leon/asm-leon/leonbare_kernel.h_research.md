# Research: sources/newlib-cygwin/libgloss/sparc_leon/asm-leon/leonbare_kernel.h

## Purpose
- Declares the central LEON bare-kernel state, thread/mutex structures, run-queue layout, protection macros, and scheduler/thread APIs.

## Important APIs/Data Structures
- Defines `struct leonbare_thread_ctx`, `struct leonbare_thread`, `struct leonbare_mutex`, `struct leonbare_kernel`, run-queue index macros, uncached access wrappers, state flags, protection macros, `LEONBARE_KR_*` accessors, and APIs for init, scheduling, threads, mutexes, and traps.

## Control Flow
- Protection macros disable traps and nest kernel/mutex critical sections; run-queue macros access shared state through uncached memory helpers.

## Dependencies
- Depends on context-switch, debug, LEON hardware, IRQ, queue, and newlib reentrancy headers.

## Integration Points
- This header is the contract binding `kernel.c`, `kernel_thread.c`, `kernel_sched.c`, `kernel_mutex.c`, `kernel_queue.c`, `kernel_context.S`, and timer callbacks.

## Risks
- Because it exposes shared structure layouts to C and assembly, field reordering or cached/uncached wrapper changes can corrupt scheduling state.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
