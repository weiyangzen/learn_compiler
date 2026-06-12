# Research: sources/newlib-cygwin/libgloss/sparc_leon/console_init.c

## Purpose
- Provides a minimal console initialization routine for the memory-mapped UART.

## Important APIs/Data Structures
- Uses the external `console` pointer and writes UART control/register values to enable console operation.

## Control Flow
- The flow is straight-line hardware initialization with no discovery logic in this file.

## Dependencies
- Depends on `console` having a valid UART base, either the default from `console.c` or AMBA-updated value from CPU init.

## Integration Points
- Runs as part of board/libgloss startup before debug or stdio output is expected to work.

## Risks
- Writing UART registers through an invalid `console` base can cause a bus fault or silent boot hang.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
