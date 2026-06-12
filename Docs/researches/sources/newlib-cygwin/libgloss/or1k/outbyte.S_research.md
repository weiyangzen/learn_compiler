# Research: sources/newlib-cygwin/libgloss/or1k/outbyte.S

## Purpose
Provides the low-level OR1K byte output routine used by write/stdio support.

## Important APIs/Data Structures
Exports `_or1k_outbyte`. Loads `_or1k_board_uart_base`, jumps to `_or1k_uart_write` when UART exists, otherwise emits simulator putc nop `0x4`.

## Control Flow
The routine checks the board UART base symbol. If nonzero, it tail-jumps to the UART writer with the byte argument intact. If zero, it emits `l.nop 0x4` for simulator character output and returns.

## Dependencies
Depends on `or1k-asm.h`, `_or1k_board_uart_base`, `_or1k_uart_write`, and simulator support for `l.nop 0x4`.

## Integration Points
Called by `_write_r` in `syscalls.c` for every output byte.

## Risks
Fallback output depends on simulator semantics and may do nothing on hardware. A mismatched build-system source name could omit this file from `libor1k.a`.

## Test/Build Signals
Build should confirm `_or1k_outbyte` is present in the archive. Runtime tests should print with UART-enabled and UART-disabled board configurations.
