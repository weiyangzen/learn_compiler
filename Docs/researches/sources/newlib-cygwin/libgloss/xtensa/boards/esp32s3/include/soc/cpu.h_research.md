# Research: sources/newlib-cygwin/libgloss/xtensa/boards/esp32s3/include/soc/cpu.h

## Purpose

`cpu.h` defines the fixed boot CPU frequency assumptions for the Xtensa ESP32S3 board support.

## Important APIs/Data Structures

- Include guard: `SOC_CPU_H`.
- Defines `CPU_FREQUENCY_MHZ 40` and `CPU_FREQUENCY_HZ` as MHz times one million.

## Control Flow

There is no runtime flow; macros are consumed at compile time by delay and UART code.

## Dependencies

It has no external includes.

## Integration Points

`soc/uart.h` uses `CPU_FREQUENCY_HZ` to compute the UART clock divider, and `sleep.S` uses `CPU_FREQUENCY_MHZ` for cycle-count delays.

## Risks

If firmware changes the CPU clock, UART baud and sleep timing become inaccurate because libgloss does not reconfigure or measure the clock.

## Test/Build Signals

Build signal is successful inclusion in board and sleep code. Runtime signals are expected UART baud rate and approximate delay duration.
