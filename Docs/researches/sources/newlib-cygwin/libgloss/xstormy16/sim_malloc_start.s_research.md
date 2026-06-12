# Research: sources/newlib-cygwin/libgloss/xstormy16/sim_malloc_start.s

## Purpose

This small assembly file defines the Xstormy16 simulator heap start symbol for newlib malloc.

## Important APIs/Data Structures

- Exports `__malloc_start`.
- Sets it to `0x7F00`, just below the simulator I/O area.

## Control Flow

There is no executable flow; the assembler emits an absolute symbol assignment.

## Dependencies

It depends on simulator memory layout reserving RAM up to the I/O area at `0x7F00`.

## Integration Points

`Makefile.inc` includes it in `libsim.a` so allocation code can locate the simulator heap boundary.

## Risks

If the simulator memory map changes, `0x7F00` may overlap usable RAM or I/O.

## Test/Build Signals

Build signals include `__malloc_start` in the simulator-linked image. Allocation tests should avoid crossing the I/O region.
