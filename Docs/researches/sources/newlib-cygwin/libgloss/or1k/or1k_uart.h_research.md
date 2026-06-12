# Research: sources/newlib-cygwin/libgloss/or1k/or1k_uart.h

## Purpose
Declares internal OR1K UART symbols used by startup, output, and callback support.

## Important APIs/Data Structures
Declares `_or1k_uart_read_cb`, `_or1k_uart_interrupt_handler`, `_or1k_uart_init`, and `_or1k_uart_write`.

## Control Flow
Header-only file; implementation lives in `or1k_uart.c` and output dispatch in `outbyte.S`.

## Dependencies
Depends on `<stdint.h>` and `board.h` for board UART symbols.

## Integration Points
Included by `or1k_uart.c`; provides a stable internal interface for code that writes to or initializes the board UART.

## Risks
No include guard is present, so repeated inclusion relies on idempotent declarations. Public callback API `or1k_uart_set_read_cb` is declared in `or1k-support.h`, not here.

## Test/Build Signals
Compile sources that include both `or1k_uart.h` and `or1k-support.h` to catch duplicate or missing declarations.
