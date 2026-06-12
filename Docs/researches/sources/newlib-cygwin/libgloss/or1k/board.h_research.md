# Research: sources/newlib-cygwin/libgloss/or1k/board.h

## Purpose
Declares the board configuration symbols consumed by OR1K startup, UART, timer, and syscall code.

## Important APIs/Data Structures
Declares memory base/size, clock frequency, UART base/baud/IRQ, and board lifecycle hooks `_or1k_board_exit`, `_or1k_board_init_early`, and `_or1k_board_init`.

## Control Flow
Header-only file with no runtime flow; C sources include it to bind against symbols supplied by board archives.

## Dependencies
Depends on `<stdint.h>` and the board object linked into the final image.

## Integration Points
Connects assembly board descriptions to C runtime code such as `crt0.S`, `or1k_uart.c`, `timer.c`, and `syscalls.c`.

## Risks
Types must match the actual symbol definitions. Some assembly board files define `_or1k_board_mem_base` as a word value while the header declares a pointer-like object.

## Test/Build Signals
Compile C users with this header and link against every board archive to catch missing or type-incompatible symbols.
