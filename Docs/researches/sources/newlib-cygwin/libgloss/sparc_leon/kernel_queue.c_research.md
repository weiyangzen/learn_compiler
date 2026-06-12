# Research: sources/newlib-cygwin/libgloss/sparc_leon/kernel_queue.c

## Purpose
- Implements helper routines for moving LEON bare threads between scheduler queues.

## Important APIs/Data Structures
- Works with `leonbare_thread_t`, `LEONBARE_KR_RUNQ`, run-queue indices, and LBTAILQ primitives.

## Control Flow
- Functions remove, insert, suspend, prepare, or kill thread queue entries while maintaining per-thread run-queue metadata.

## Dependencies
- Depends on `queue.h`, `leonbare_kernel.h`, debug macros, and IRQ/kernel critical-section expectations.

## Integration Points
- Used by thread lifecycle, mutex blocking/wakeup, and scheduler tick rotation.

## Risks
- Queue helper bugs have broad blast radius because every scheduling decision reads these intrusive links.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
