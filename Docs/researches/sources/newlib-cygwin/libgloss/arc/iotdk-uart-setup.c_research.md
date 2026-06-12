# Research: sources/newlib-cygwin/libgloss/arc/iotdk-uart-setup.c

## Purpose

`iotdk-uart-setup.c` provides IoTDK board low-level UART initialization, including clock enable.

## Important APIs and Data Structures

The exported API is `_setup_low_level(void)`. It writes `0x01` to UART clock-enable offset `0xC0` from base `0x80014000`, then calls `_uart_8250_setup()` with AUX-mapped registers, 16 MHz clock, and 115200 baud.

## Control Flow

The function enables the UART clock before configuring divisor, line control, interrupts, FIFO, and modem control through the shared driver.

## Dependencies

It depends on `arc-specific.h` for AUX writes, `uart-8250.h`, and IoTDK register layout.

## Integration Points

This object is built as `libiotdk_uart.a` for IoTDK specs.

## Risks

The register mapping is board-specific and uses AUX addressing. Wrong address or enable sequence leaves the UART inaccessible.

## Test and Build Signals

Build signals are creation of the IoTDK UART archive. Runtime signals are enabled UART clock and working console I/O.
