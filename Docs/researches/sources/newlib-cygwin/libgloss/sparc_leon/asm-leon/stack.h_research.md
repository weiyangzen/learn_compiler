# Research: sources/newlib-cygwin/libgloss/sparc_leon/asm-leon/stack.h

## Purpose
- Defines stack alignment, frame sizing, and stack helper contracts for LEON thread setup.

## Important APIs/Data Structures
- Exports `WINDOWSIZE`, `ARGPUSHSIZE`, `ARGPUSH`, `MINFRAME`, `STACK_GROWTH_DOWN`, `STACK_ALIGN`, and `SA(X)`.

## Control Flow
- No direct runtime flow is present; C thread creation and assembly context switch code consume the constants.

## Dependencies
- Depends on SPARC ABI stack-frame rules and includes `<sys/types.h>` for non-assembly C consumers.

## Integration Points
- Integrated with `kernel_thread.c` when constructing a new thread's initial context and stack body.

## Risks
- Incorrect stack alignment or frame reservation can cause register-window traps or corrupted return paths.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
