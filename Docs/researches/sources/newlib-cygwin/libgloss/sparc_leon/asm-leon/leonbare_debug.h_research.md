# Research: sources/newlib-cygwin/libgloss/sparc_leon/asm-leon/leonbare_debug.h

## Purpose
- Defines the bare-kernel debug and assert macro layer used throughout scheduler, mutex, queue, and thread code.

## Important APIs/Data Structures
- Exports debug flag bits, `LBDEBUG_PRINTF`, `LBDEBUG_*` macros, `LBPASSERT`, `LBDEBUG_FNCALL`, `LBDEBUG_FNEXIT`, and conditional declarations for `leonbare_debug`.

## Control Flow
- When debug/assert macros are enabled at compile time, code emits formatted messages through `dbgleon_printf`; otherwise most macros compile away.

## Dependencies
- Depends on `leondbg.h` for the low-level debug printer and compile-time symbols such as `LBDEBUG_DO_DEBUG`/`LBDEBUG_DO_ASSERT`.

## Integration Points
- Integrated into nearly every `kernel_*.c` file to verify run queues and trace scheduler operations without a full OS logging stack.

## Risks
- Disabled macros can hide invariant violations; enabled macros add console dependencies and can perturb timing-sensitive interrupt/scheduler paths.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
