# Research: sources/newlib-cygwin/libgloss/sparc_leon/contextswitch.c

## Purpose
- Complements assembly context switching with C-side setup and FPU-state bookkeeping.

## Important APIs/Data Structures
- Defines `_do_thread_setjmp` and `thread_longjmp`; uses `threadctx_t`, `THREAD_JB_*`, `_switch_to`, and `fpustate_current`.

## Control Flow
- `_do_thread_setjmp` initializes WIM/FPU fields in the saved context; `thread_longjmp` normalizes a zero return value, restores FPU context, and jumps through `_switch_to`.

## Dependencies
- Depends on `leon.h`, `leonstack.h`, `irq.h`, `time.h`, and `contextswitch.h` plus `_FLAT`/`_SOFT_FLOAT` build modes.

## Integration Points
- Used by the thread scheduler and thread creation paths as the C wrapper around low-level register restoration.

## Risks
- The WIM calculation assumes SPARC register-window count and layout; build-mode mismatches with assembly will break resume.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
