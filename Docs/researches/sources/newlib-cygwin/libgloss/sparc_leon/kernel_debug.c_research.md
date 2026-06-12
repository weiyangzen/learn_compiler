# Research: sources/newlib-cygwin/libgloss/sparc_leon/kernel_debug.c

## Purpose
- Implements optional scheduler and thread invariant checking/debug printing for the LEON bare kernel.

## Important APIs/Data Structures
- Defines verification/printing routines such as `leonbare_sched_verify` and queue display helpers, gated by debug/assert macros.

## Control Flow
- When enabled, it walks run queues and all-thread queues, checks queue indices and ownership, and prints diagnostics through debug output.

## Dependencies
- Depends on queue macros, kernel structures, `leonbare_debug.h`, stack/trap headers, and varargs support.

## Integration Points
- Used by `LEONBARE_VERIFYSCHED` and `LEONBARE_PRINTQUEUES` macros in scheduler code.

## Risks
- Debug walks must not run while queues are being mutated without protection; output can also perturb timing.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
