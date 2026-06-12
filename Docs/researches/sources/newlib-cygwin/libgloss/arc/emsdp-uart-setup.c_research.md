# Research: sources/newlib-cygwin/libgloss/arc/emsdp-uart-setup.c

## Purpose

`emsdp-uart-setup.c` provides EMSDP board low-level UART initialization.

## Important APIs and Data Structures

The exported API is `_setup_low_level(void)`. It configures `_uart_8250_setup()` with base `0xf0004000`, memory-mapped registers, a 100 MHz UART clock, and 115200 baud.

## Control Flow

Startup calls `_setup_low_level`; the function fills constants and invokes the shared 8250 driver setup, then returns zero.

## Dependencies

It depends on `uart-8250.h` and the EMSDP board UART memory map.

## Integration Points

This object is built into `libemsdp_uart.a` and is selected by EMSDP specs alongside the shared UART driver.

## Risks

Wrong base address or clock produces silent console failure or incorrect baud rate. There is no probing or error handling beyond the driver call.

## Test and Build Signals

Build signals are creation of `libemsdp_uart.a`. Runtime signals are working stdin/stdout/stderr through the 8250 polling driver on EMSDP hardware or model.
