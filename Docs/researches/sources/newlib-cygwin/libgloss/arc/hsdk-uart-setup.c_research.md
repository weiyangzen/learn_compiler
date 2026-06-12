# Research: sources/newlib-cygwin/libgloss/arc/hsdk-uart-setup.c

## Purpose

`hsdk-uart-setup.c` provides HSDK board low-level UART initialization.

## Important APIs and Data Structures

The exported API is `_setup_low_level(void)`. It calls `_uart_8250_setup()` with base `0xf0005000`, memory-mapped registers, a 33333333 Hz clock, and 115200 baud.

## Control Flow

Startup invokes `_setup_low_level`, which initializes the shared polling 8250 driver and returns zero.

## Dependencies

It depends on `uart-8250.h` and the HSDK UART memory map.

## Integration Points

This object is packaged as `libhsdk_uart.a` for HSDK specs.

## Risks

Incorrect clock or base constants cause broken or garbled console I/O. No hardware probe validates the setup.

## Test and Build Signals

Build signals are creation of `libhsdk_uart.a`. Runtime signals are working console input/output at the expected baud rate.
