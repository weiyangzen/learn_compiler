# Research: sources/newlib-cygwin/libgloss/or1k/boards/tmpl.S

## Purpose
Provides an assembly template for adding new OR1K board descriptions.

## Important APIs/Data Structures
Contains placeholder weak definitions for board memory, clock, UART, exit, early init, and normal init symbols.

## Control Flow
Runtime flow mirrors real board files: exit emits a simulator nop and loops, while init hooks return immediately. The placeholder values mostly disable memory/UART until edited.

## Dependencies
Depends on `or1k-asm.h` and `or1k-nop.h`.

## Integration Points
Serves as a source template for board archives consumed by OR1K startup and device support.

## Risks
The exit hook uses `OR1K_NOP_EXIT_SILENT`, which is not defined in `or1k-nop.h`; real boards use `OR1K_NOP_K_EXIT_QUIET`. Leaving placeholder memory size at 0 prevents a usable stack/heap.

## Test/Build Signals
Do not build this as a real board without replacing TODO values and correcting the nop constant. Assembly should fail or warn if the undefined exit macro remains.
