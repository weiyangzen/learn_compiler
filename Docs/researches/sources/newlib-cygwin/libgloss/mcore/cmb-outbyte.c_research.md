# Research: sources/newlib-cygwin/libgloss/mcore/cmb-outbyte.c

## Purpose
CMB1200 UART transmit helper.

## Important APIs/Data Structures
`outbyte(char ch)`, UART register constants, `TRDY`, `GDB_QUOTE_CHAR`.

## Control Flow
Polls the UART status register until transmit-ready, sends the GDB quote character, waits again, then sends the payload byte.

## Dependencies
`<_ansi.h>` and memory-mapped UART0 at `0x10009000`.

## Integration Points
Backs `_write` and `_print` for the CMB library.

## Risks
Hard-coded UART base and quote protocol are board-specific; polling can hang if hardware is absent.

## Test/Build Signals
Runtime signal is bytes appearing on UART after ready polling.
