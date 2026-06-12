# Research: sources/newlib-cygwin/libgloss/arc/emsk-uart-setup.c

## Purpose

`emsk-uart-setup.c` provides EMSK board low-level UART initialization.

## Important APIs and Data Structures

The exported API is `_setup_low_level(void)`. It reads auxiliary register `0x20a` to find the peripheral base, adds `0x9000` for UART, and calls `_uart_8250_setup()` with a 50 MHz clock and 115200 baud.

## Control Flow

The function computes the memory-mapped UART base at runtime from the DMP peripheral auxiliary register, initializes the shared 8250 driver, and returns zero.

## Dependencies

It depends on `arc-specific.h` for `read_aux_reg`, `uart-8250.h`, and the EMSK peripheral mapping convention.

## Integration Points

This object is packaged as `libemsk_uart.a` and used by EMSK board specs.

## Risks

If the DMP register is unavailable or the offset changes, console setup points at the wrong address. There is no readiness probe before marking UART initialized.

## Test and Build Signals

Build signals are compilation into the EMSK UART archive. Runtime signals are correct UART output/input at 115200 baud on EMSK targets.
