# Research: sources/newlib-cygwin/libgloss/visium/serial-inbyte.c

## Purpose

`serial-inbyte.c` provides the Visium polling character input primitive for serial libgloss.

## Important APIs/Data Structures

- Entry point: `inbyte(void)`.
- Uses memory-mapped receive data and queue-status registers.
- Register addresses differ under `__VISIUM_ARCH_MCM__`.

## Control Flow

`inbyte` spins until the receive FIFO status is nonzero, then reads one byte from the receive data register and returns its low eight bits.

## Dependencies

It depends on the Visium board memory map and volatile accesses to hardware registers.

## Integration Points

Shared serial `read` or console input code can call `inbyte` as the byte-level backend.

## Risks

The function busy-waits forever if no byte arrives or the address map is wrong. It has no timeout or error handling.

## Test/Build Signals

Hardware/simulator tests should feed one byte into the UART and verify the returned value, including both MCM and non-MCM address configurations where relevant.
