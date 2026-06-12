# Research: sources/newlib-cygwin/libgloss/sparc_leon/kernel_debug_var.c

## Purpose
- Defines the global debug mask variable for LEON bare-kernel diagnostics.

## Important APIs/Data Structures
- Exports `int leonbare_debug = -1`.

## Control Flow
- No control flow exists; debug macros read this variable when `LBDEBUG_DO_DEBUG` is enabled.

## Dependencies
- Depends on the same kernel/debug includes as other debug files for consistent declarations.

## Integration Points
- Provides a single runtime switch for verbose scheduler, queue, thread, and assert output.

## Risks
- A default of `-1` enables all bits when debug is compiled in, which can produce heavy output in timing-sensitive paths.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
