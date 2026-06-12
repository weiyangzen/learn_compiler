# Research: sources/newlib-cygwin/libgloss/sparc_leon/console.c

## Purpose
- Defines the default memory-mapped console UART pointer for LEON bare-metal I/O.

## Important APIs/Data Structures
- Exports global `int *console`, initialized to the legacy UART base `0x80000100`.

## Control Flow
- No functions are implemented; later CPU init can overwrite `console` after AMBA discovery.

## Dependencies
- Depends on no LEON headers, only the memory-mapped UART convention.

## Integration Points
- Used by `io.c`, `console_dbg.c`, and `console_init.c` as the UART register base.

## Risks
- The default address is only valid on matching boards; relying on it before AMBA discovery can hang console output.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
