# Research: sources/newlib-cygwin/libgloss/xtensa/boards/esp32s3/include/soc/uart.h

## Purpose

`uart.h` defines ESP32S3 UART0 MMIO constants and the character-output prototype for Xtensa board support.

## Important APIs/Data Structures

- Include guard: `SOC_UART_H`.
- Includes `<soc/cpu.h>` and `<register_access.h>`.
- Defines baud rate `115200`, `UART0_TX_ADDR`, `UART0_BASE` `0x60000000`, clock-divider/status registers, `UART0_CLKDIV_VAL`, and `UART0_TXFIFO_CNT` using mask `0x3ff`.
- Declares `board_uart_write_char(char c)`.

## Control Flow

The macros compute register addresses and read the FIFO count at each use; no executable code is emitted by the header.

## Dependencies

It depends on CPU frequency macros and volatile register access macros.

## Integration Points

`board.c` and `syscalls.c` include this header to initialize and use UART output when semihosting is not enabled.

## Risks

Incorrect base addresses or FIFO masks cause hangs or missing output. The divider assumes a 40 MHz CPU clock.

## Test/Build Signals

Build validation is successful board compilation; runtime validation is UART output at the configured baud rate.
