# Research: sources/newlib-cygwin/libgloss/sparc_leon/asm-leon/jiffies.h

## Purpose
- Defines Linux-style jiffies time arithmetic and exposes the global timekeeping state for the LEON runtime.

## Important APIs/Data Structures
- Exports `jiffies_64`, `xtime`, the `jiffies` low-word macro, `TICK_NSEC`, `INITIAL_JIFFIES`, and wrap-safe macros `time_after`, `time_before`, `time_after_eq`, and `time_before_eq`.

## Control Flow
- No executable flow exists here; the macros are used by `gettimeofday.c` and scheduler/timer code to compare tick values safely across unsigned wrap.

## Dependencies
- Depends on `types.h`, `clock.h`, and `linkage.h`; the `jiffies` macro assumes the 64-bit counter layout used by SPARC big-endian storage.

## Integration Points
- Provides the time base that timer interrupts advance and that newlib time functions read.

## Risks
- The `jiffies` pointer arithmetic is architecture-sensitive; endian or alignment changes can make it read the wrong half of `jiffies_64`.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
