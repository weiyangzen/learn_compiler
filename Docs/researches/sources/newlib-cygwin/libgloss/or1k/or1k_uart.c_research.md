# Research: sources/newlib-cygwin/libgloss/or1k/or1k_uart.c

## Purpose
Implements NS16550-like UART initialization, byte output, and receive callback support for OR1K boards.

## Important APIs/Data Structures
Defines UART register offset macros, `_or1k_uart_read_cb`, `_or1k_uart_interrupt_handler`, `_or1k_uart_init`, `_or1k_uart_write`, and `or1k_uart_set_read_cb`.

## Control Flow
`_or1k_uart_init` checks for a nonzero UART base, clears callback, computes the divisor from board clock/baud, programs divisor latch and 8N1 line control, clears FIFOs, and disables interrupts. `_or1k_uart_write` busy-waits for transmit FIFO empty before writing. `or1k_uart_set_read_cb` stores a callback, enables receive interrupts, registers the UART interrupt handler, and unmasks the board IRQ.

## Dependencies
Depends on `or1k-support.h` register macros, `or1k_uart.h`, board UART symbols, and interrupt registration/masking APIs.

## Integration Points
Called by `crt0.S` during startup when a board UART base is configured; used by `_or1k_outbyte` and application-level UART callback registration.

## Risks
The interrupt handler condition appears to use `||` between mutually exclusive RDA and timeout checks, causing it to return for all IIR values; receive callbacks may never fire. Baud divisor calculation can divide by zero if board baud is 0 with nonzero base.

## Test/Build Signals
Runtime tests should verify transmit output, divisor programming, callback interrupt dispatch, and behavior when UART base is 0.
