# Research: sources/newlib-cygwin/libgloss/visium/serial-outbyte.c

## Purpose

`serial-outbyte.c` provides the Visium character output primitive for serial libgloss.

## Important APIs/Data Structures

- Entry point: `outbyte(char byte)`.
- Writes to a memory-mapped transmit-data register.
- Register address is selected by `__VISIUM_ARCH_MCM__`.

## Control Flow

`outbyte` writes the byte directly to the transmit register and returns; it does not poll for FIFO space.

## Dependencies

It depends on the Visium UART memory map and volatile stores.

## Integration Points

Common serial `write`/`print` code can use this as its lowest-level output hook.

## Risks

Without a ready check, characters can be dropped if hardware requires transmit FIFO polling. Wrong architecture macros target the wrong register.

## Test/Build Signals

Runtime signal is visible serial output for individual bytes on both supported address maps.
