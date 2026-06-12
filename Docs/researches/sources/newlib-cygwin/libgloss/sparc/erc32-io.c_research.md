# Research: sources/newlib-cygwin/libgloss/sparc/erc32-io.c

## Purpose
This file implements polling serial byte I/O for ERC32 targets.

## Important APIs/Data Structures
It exports `outbyte(int c)` and `inbyte(void)`. Constants name memory-mapped UART registers `RXADATA`, `RXBDATA`, and `RXSTAT`; `USE_PORT_A` selects port A masks.

## Control Flow
Each function selects the data register and ready mask, spins on `RXSTAT` until ready, then writes or reads one character.

## Dependencies
It depends on ERC32 memory-mapped UART addresses and volatile access ordering. There are no included headers.

## Integration Points
Common print/read stubs and debugger code use `outbyte` and `inbyte` as the lowest-level console transport for ERC32 builds.

## Risks
Polling loops can hang forever if the UART is absent or misconfigured. Port selection is compile-time and the masks are hardware-specific.

## Test/Build Signals
Build signals are simple C compilation. Runtime checks should transmit and receive bytes on the selected ERC32 UART in SIS or hardware.
