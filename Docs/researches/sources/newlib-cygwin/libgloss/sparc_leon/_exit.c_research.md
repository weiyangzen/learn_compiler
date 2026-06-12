# Research: sources/newlib-cygwin/libgloss/sparc_leon/_exit.c

## Purpose
This file implements the LEON bare-metal `_exit` routine.

## Important APIs/Data Structures
It exports `void _exit(int status)`. The status parameter is accepted but not used directly.

## Control Flow
The function executes inline assembly `mov 1, %g1; ta 0;`, requesting the monitor/simulator exit trap.

## Dependencies
It depends on SPARC trap semantics for LEON execution environments and whatever monitor or simulator handles `ta 0` with `%g1 == 1`.

## Integration Points
Newlib `exit` and startup fall-through paths use `_exit` as the terminal low-level routine in `libleonbare.a`.

## Risks
The exit status is not passed through. If the trap is not handled, control-flow behavior is target-dependent and there is no explicit infinite loop fallback.

## Test/Build Signals
Build signals are successful SPARC inline assembly compilation. Runtime tests should confirm the simulator or board monitor stops execution on this trap.
