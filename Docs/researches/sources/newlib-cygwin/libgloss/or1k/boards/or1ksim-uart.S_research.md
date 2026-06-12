# Research: sources/newlib-cygwin/libgloss/or1k/boards/or1ksim-uart.S

## Purpose
Provides the assembly board-description object for the or1ksim with UART OR1K target.

## Important APIs/Data Structures
Defines weak board symbols `_or1k_board_mem_base=0x0`, `_or1k_board_mem_size=0x800000`, `_or1k_board_clk_freq=100000000`, `_or1k_board_uart_base=0x90000000`, `_or1k_board_uart_baud=115200`, `_or1k_board_uart_IRQ=2`, plus `_or1k_board_exit`, `_or1k_board_init_early`, and `_or1k_board_init`.

## Control Flow
Startup code reads these symbols during reset. The exit hook emits an OR1K simulator `l.nop` exit code for quiet simulator exit and then loops forever. Early and normal init hooks immediately return.

## Dependencies
Depends on `../include/or1k-asm.h` for delay-slot macros and `../include/or1k-nop.h` for simulator nop encodings.

## Integration Points
Linked through the board archive declared in `Makefile.inc`; consumed by `crt0.S`, `or1k_uart.c`, `timer.c`, and `_exit` in `syscalls.c`.

## Risks
Wrong memory size or clock frequency breaks stack placement, heap layout, and timer/UART baud calculation. UART base 0 disables UART output even when baud/IRQ fields are nonzero.

## Test/Build Signals
Build signal is a board archive exporting the weak symbols. Runtime signal is successful boot, correct stack placement, usable UART when base is nonzero, and simulator-recognized exit nop.
