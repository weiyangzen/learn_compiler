# Research: sources/newlib-cygwin/libgloss/mips/array-io.c

## Purpose
Board I/O helpers for the Array Tech RAID disk controller MIPS target.

## Important APIs/Data Structures
Defines `outbyte`, `inbyte`, `led_putnum`, `zylons`, and `delay`. Uses `PUTCHAR` and `GETCHAR` macros from `mips.h`.

## Control Flow
`outbyte` writes a byte through `PUTCHAR`; `inbyte` reads through `GETCHAR`; `led_putnum` reports unimplemented LED support and falls back to `putnum`; `zylons` reports unimplemented; `delay` spins with a simple arithmetic loop.

## Dependencies
Depends on `mips.h` monitor I/O macros and diagnostic helpers `print` and `putnum`.

## Integration Points
Provides low-level byte I/O for higher-level MIPS libgloss read/write/diagnostic code on this board.

## Risks
Unimplemented LED/zylon behavior can surprise diagnostics. Busy-wait delay is timing-unstable across CPU speeds and optimization.

## Test/Build Signals
Console byte I/O should work through board macros; LED-specific tests should observe fallback messages.
