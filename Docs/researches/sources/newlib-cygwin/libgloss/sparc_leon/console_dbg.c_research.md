# Research: sources/newlib-cygwin/libgloss/sparc_leon/console_dbg.c

## Purpose
- Implements lightweight formatted debug output over the LEON APB UART.

## Important APIs/Data Structures
- Important routines include internal string/format helpers, `lo_sprintf`, `dbgleon_printf`, and UART polling helpers using `LEON23_APBUART_Regs_Map`.

## Control Flow
- Formatting builds output into buffers and the UART path polls transmit status with a timeout before writing bytes.

## Dependencies
- Depends on `leoncompat.h`, `leon.h`, C varargs, and the global console/UART register state.

## Integration Points
- Backs `leondbg.h` and `leonbare_debug.h`, giving kernel assertions and traces a low-level output path.

## Risks
- Polling output in interrupt or scheduler paths can stall execution if UART status never reaches ready.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
