# Research: sources/newlib-cygwin/libgloss/m68hc11/sci-inout.S

## Purpose

Implements polled serial byte input and output for M68HC11 and M68HC12 SCI hardware. It supplies the primitive console hooks used by the pseudo syscall layer.

## Important APIs and Data Structures

Exports `outbyte`, `inbyte`, and `_sci_init`. Defines either `_m68hc12_ports` with SC0 register offsets or `_m68hc11_ports` with BAUD/SCCR/SCSR/SCDR offsets. The `ret` macro adapts to `__USE_RTC__` and short/long int mode.

## Control Flow

Each public byte routine first branches to `_sci_init`. Initialization lazily programs the SCI base pointer, baud divisor/control registers, and transmitter/receiver enable bits. `outbyte` polls the transmit-ready bit before writing the data register; `inbyte` polls receive-ready before returning a byte.

## Dependencies

Depends on target predefines such as `mc68hc12`, `__HAVE_SHORT_INT__`, and `__USE_RTC__`. The register addresses and baud constants are hard-coded for the expected SCI mapping.

## Integration Points

`syscalls.c` calls `outbyte` and `inbyte` for `write` and `read`. Applications may also use these symbols directly as board-level console primitives.

## Risks

The routines busy-wait forever if the SCI is absent, disabled, or clocked incorrectly. The M68HC12 path stores a sentinel in `_m68hc12_ports` and decrements it after init, so register-base assumptions must match the CPU variant. Baud values are fixed, not negotiated.

## Test and Build Signals

Signals include successful assembly under both M68HC11 and M68HC12 configurations, visible serial output from `write`, and blocking input returning bytes through `read`.
