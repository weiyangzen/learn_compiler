# Research: sources/newlib-cygwin/libgloss/rs6000/mcount.S

## Purpose
PowerPC `_mcount` assembly hook for profiling-instrumented RS/6000 builds.

## Important APIs/Data Structures
Exports `_mcount` through `FUNC_START`/`FUNC_END` macros from `ppc-asm.h`.

## Control Flow
Compiler-inserted profiling calls enter `_mcount`; the routine preserves required state and returns to the instrumented function path.

## Dependencies
Depends on PowerPC ABI register save rules and any profiling runtime linked above it.

## Integration Points
Included as a common object in RS/6000 board-support libraries.

## Risks
Register preservation mistakes corrupt every profiled function call.

## Test/Build Signals
Profiled test links without unresolved `_mcount` and runs without call-entry corruption validate it.
