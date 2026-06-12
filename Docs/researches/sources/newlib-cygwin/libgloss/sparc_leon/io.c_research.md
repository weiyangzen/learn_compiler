# Research: sources/newlib-cygwin/libgloss/sparc_leon/io.c

## Purpose
- Provides low-level polled console input/output primitives for the memory-mapped UART.

## Important APIs/Data Structures
- Uses `console`, UART status bits `DREADY` and `TREADY`, and implements character I/O routines expected by libgloss/newlib stubs.

## Control Flow
- Output waits until transmit-ready then writes a byte; input checks receive-ready and reads UART data.

## Dependencies
- Depends on the global `console` pointer and the target UART register layout.

## Integration Points
- Forms the backend for basic stdio/syscall console behavior in the bare LEON environment.

## Risks
- Polling a bad or unresponsive UART base can hang; there is no scheduler-aware blocking in these primitives.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
