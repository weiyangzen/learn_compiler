# Research: sources/newlib-cygwin/libgloss/sparc_leon/kernel_mm.c

## Purpose
- Provides the bare-kernel memory allocation surface used by thread and synchronization code.

## Important APIs/Data Structures
- Implements kernel allocation/free helpers declared by `leonbare_kernel.h`.

## Control Flow
- The flow delegates to the available C allocation primitives and returns memory for kernel objects such as threads or mutexes.

## Dependencies
- Depends on kernel headers, debug/assert macros, and the C runtime allocator being initialized.

## Integration Points
- Used by thread creation and mutex creation paths in the bare scheduler.

## Risks
- There is little policy here; allocation failure handling depends on callers, and bare-metal heap setup must be correct.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
