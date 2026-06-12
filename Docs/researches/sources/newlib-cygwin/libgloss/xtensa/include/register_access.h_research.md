# Research: sources/newlib-cygwin/libgloss/xtensa/include/register_access.h

## Purpose

This header provides simple volatile MMIO read/write macros for Xtensa board support.

## Important APIs/Data Structures

- Include guard: `REGISTER_ACCESS_H`.
- `WRITE_REGISTER(addr, val)` stores a `uint32_t` to a volatile pointer.
- `READ_REGISTER(addr)` loads a `uint32_t` from a volatile pointer.

## Control Flow

The macros expand inline at call sites and perform direct volatile memory accesses.

## Dependencies

It expects includers to have `uint32_t` available; board headers include it through C sources that include `<stdint.h>`.

## Integration Points

`soc/uart.h` uses these macros for UART clock and FIFO registers.

## Risks

No barriers are emitted beyond volatile semantics. Misaligned or invalid addresses will fault or hang hardware.

## Test/Build Signals

Build signal is successful board compilation; runtime signal is functioning MMIO UART access.
