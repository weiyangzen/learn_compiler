# Research: sources/newlib-cygwin/libgloss/or1k/interrupts.c

## Purpose
Provides C-side interrupt handler tables and status-register interrupt enable helpers for OR1K.

## Important APIs/Data Structures
Defines handler and data pointer tables in scalar or multicore form. Exports `or1k_interrupt_handler_add`, `or1k_interrupts_enable`, `or1k_interrupts_disable`, and `or1k_interrupts_restore`.

## Control Flow
Registration stores a handler/data pair for the given line and current core. Enable/disable/restore read SR with `or1k_mfspr`, modify the IEE bit using generated macros, write SR back, and return previous IEE state where needed.

## Dependencies
Depends on `or1k-support.h`, `or1k-sprs.h`, and `or1k-internals.h`.

## Integration Points
Feeds `_or1k_interrupt_handler` in assembly and critical-section helpers in `util.c` and `_sbrk_r`.

## Risks
No bounds checking on interrupt IDs. Multicore tables must be allocated before registration.

## Test/Build Signals
Tests should register boundary IRQ lines, check SR IEE save/restore behavior, and validate multicore table indexing when compiled with `__OR1K_MULTICORE__`.
