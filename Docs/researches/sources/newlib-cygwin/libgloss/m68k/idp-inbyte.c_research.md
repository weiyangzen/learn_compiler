# Research: sources/newlib-cygwin/libgloss/m68k/idp-inbyte.c

## Purpose

Implements blocking byte input from the Motorola IDP board DUART channel A.

## Important APIs and Data Structures

Exports `char inbyte(void)`. Defines `DUART_ADDR`, `READREG`, and `WRITEREG` for the board's sparse 8-bit MC68681 mapping; uses `DUART_SRA` and `DUART_RBA` from `mc68681reg.h`.

## Control Flow

It polls status bit 0 until receive data is available, then reads and returns the channel A receive buffer.

## Dependencies

Depends on the DUART being mapped at `0x00B00000` with registers spaced every four bytes and valid data on byte lane 3.

## Integration Points

Included in `libidp.a` and `libidpgdb.a` as the console input primitive for classic m68k IDP support.

## Risks

The function busy-waits forever if no byte arrives or hardware mapping is wrong. It only supports channel A.

## Test and Build Signals

Signals include successful reads from the DUART under monitor/board tests and console input reaching higher-level `read` wrappers.
