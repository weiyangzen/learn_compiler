# Research: sources/newlib-cygwin/libgloss/mcore/cmb-exit.c

## Purpose
CMB board exit trap implementation for MCore.

## Important APIs/Data Structures
`_exit(int val)`.

## Control Flow
Loops forever executing the `bkpt` instruction.

## Dependencies
`<_ansi.h>` and MCore inline assembly.

## Integration Points
Terminates programs by handing control to a debugger/monitor breakpoint.

## Risks
Never returns and does not communicate the exit value except through debugger context.

## Test/Build Signals
Runtime signal is a breakpoint loop on exit.
