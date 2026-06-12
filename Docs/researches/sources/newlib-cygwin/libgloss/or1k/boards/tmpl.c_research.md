# Research: sources/newlib-cygwin/libgloss/or1k/boards/tmpl.c

## Purpose
Provides a C template for OR1K board configuration symbols.

## Important APIs/Data Structures
Defines weak unsigned long board memory, clock, and UART variables plus weak `_or1k_board_exit` and `_or1k_board_init` functions.

## Control Flow
There is no early-init hook here. The exit hook spins forever and the normal init hook returns.

## Dependencies
Depends only on C compiler support for `__attribute__((weak))`.

## Integration Points
Can be copied or adapted for boards whose configuration does not require pre-stack assembly early initialization.

## Risks
Default zero memory and UART values are not bootable as-is. Lack of `_or1k_board_init_early` means it must rely on the weak default in `crt0.S` or another object.

## Test/Build Signals
Compile and link with `crt0.S` to ensure all required board symbols resolve; runtime boot requires replacing all TODO values.
