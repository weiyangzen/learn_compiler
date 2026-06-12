# Research: sources/newlib-cygwin/libgloss/sparc_leon/locore_atexit.c

## Purpose
- Provides local atexit/reentrancy support glue for the LEON bare newlib environment.

## Important APIs/Data Structures
- Uses `<stdlib.h>`, `<reent.h>`, and `<sys/lock.h>` to provide the runtime symbols needed by newlib exit handling.

## Control Flow
- The code initializes or exposes atexit data structures so registered termination callbacks can be tracked.

## Dependencies
- Depends on newlib's internal reentrancy and lock interfaces.

## Integration Points
- Integrated by the C runtime path that calls `exit` after `main` or otherwise needs libc cleanup callbacks.

## Risks
- Newlib internals can vary by version; mismatches show up as link errors or broken destructor/atexit handling.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
