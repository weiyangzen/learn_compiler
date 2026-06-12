# Research: sources/newlib-cygwin/libgloss/sparc/salib-701.c

## Purpose
This file provides standalone serial, cache, and trap-vector support for the SPARClet 701 board.

## Important APIs/Data Structures
It defines memory-mapped cache and USART constants, `getDebugChar`, `putDebugChar`, optional debug printers, assembly helpers `rdtbr` and `wrtbr`, `struct trap_entry`, `fltr_proto`, `copy_vectors`, `disable_cache`, `flush_i_cache`, and `exceptionHandler`.

## Control Flow
Serial input/output polls USART status bits before reading or writing. `copy_vectors` copies the current 256-entry trap table to linker-provided `__trap_vectors` and updates TBR. Cache routines disable controller state and flush D/I cache effects. `exceptionHandler` patches a trap entry to branch to a requested routine.

## Dependencies
It depends on SPARClet 701 memory maps, `__trap_vectors` from the linker script, inline assembly for TBR access, and debugger stub expectations for `getDebugChar`/`putDebugChar`.

## Integration Points
`Makefile.inc` includes this in `libsplet701.a`; SPARClet debugger stubs use the serial and trap-vector hooks.

## Risks
Hard-coded addresses and cache geometry make this board-specific. Polling serial routines can hang if hardware is absent, and trap entry patching depends on instruction encoding.

## Test/Build Signals
Build signals are compilation for SPARClet and link resolution of `__trap_vectors`. Runtime checks should confirm serial transport, vector relocation, breakpoint visibility after cache flush, and trap installation.
