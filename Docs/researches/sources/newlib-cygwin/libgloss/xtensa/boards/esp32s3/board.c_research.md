# Research: sources/newlib-cygwin/libgloss/xtensa/boards/esp32s3/board.c

## Purpose

`board.c` implements the ESP32S3 board hooks used by Xtensa libgloss for UART initialization and character output.

## Important APIs/Data Structures

- `board_init()` writes `UART0_CLKDIV_VAL` to `UART0_CLKDIV_REG`.
- `board_uart_write_char(char c)` waits for an empty TX FIFO, emits `\r` before `\n`, then writes the character to `UART0_TX_ADDR`.

## Control Flow

Startup calls `board_init`. Console output calls `board_uart_write_char`, which polls `UART0_TXFIFO_CNT` until zero and performs the MMIO writes.

## Dependencies

It depends on `<soc/uart.h>` for addresses and `WRITE_REGISTER`/`READ_REGISTER` macros.

## Integration Points

`Makefile.inc` adds this file to `libgloss.a` when the matching board conditional is enabled.

## Risks

The busy wait can hang if the UART status register is wrong or the FIFO never drains. Address constants differ between ESP32 and ESP32S3.

## Test/Build Signals

Runtime signal is correct 115200 baud output with CRLF translation on UART0.
