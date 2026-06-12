# Research: sources/newlib-cygwin/libgloss/xtensa/crt1-boards.S

## Purpose

This Xtensa board startup file establishes the C execution environment for hardware/board targets and calls `main`.

## Important APIs/Data Structures

- Exported `_start`.
- Initializes `INTENABLE`, `WINDOWSTART`, `WINDOWBASE`, `VECBASE`, stack pointer, and `PS`.
- Optionally calls weak `__memmap_init` and weak `__semihosting_init`.
- Clears BSS with `memset`, calls `board_init`, calls `__clibrary_init`, then `main`, then `exit`.
- Provides weak default argc/argv/envp data.

## Control Flow

Startup disables interrupts, initializes windowed ABI state and vectors, sets `sp`, enables user/window-exception PS bits, performs memory-map setup, clears BSS, initializes semihosting if present, initializes the board, initializes the C library, calls `main(1, argv, envp)`, and exits with the return value.

## Dependencies

It depends on `xtensa/corebits.h`, linker symbols `__stack`, `__bss_start`, `_end`, vector table symbols, `memset`, `board_init`, `__clibrary_init`, `main`, and `exit`.

## Integration Points

`Makefile.inc` installs `crt1-boards.o` for board ELF specs and links it with board-specific `board.c`.

## Risks

BSS clearing assumes `__bss_start` and `_end` describe a contiguous region. Weak hooks may be absent; board init must be present for real UART output.

## Test/Build Signals

Runtime tests should verify BSS zeroing, vector base setup, UART init, constructors/destructors, and correct argc/argv/envp delivery.
