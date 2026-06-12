# Research: sources/newlib-cygwin/libgloss/or1k/crt0.S

## Purpose
Provides OR1K reset vectors, exception vector stubs, stack/heap-related startup setup, constructors, board initialization, `main` dispatch, and exit handoff.

## Important APIs/Data Structures
Defines `_or1k_reset`, `_or1k_start`, `_or1k_stack_size`, `_or1k_exception_stack_size`, `_or1k_exception_level`, and the `CALL_EXCEPTION_HANDLER` macro. References board symbols, `_or1k_cache_init`, `_or1k_init`, `_or1k_libc_impure_init`, `_init`, `_fini`, `atexit`, `_or1k_uart_init`, `main`, `exit`, and `_exit`.

## Control Flow
Reset clears registers, sets supervisor mode, disables tick mode, and jumps to `_or1k_start`. Startup initializes caches, handles multicore boot barriers when enabled, calls early board init, clears BSS, computes exception and normal stack regions from board memory, initializes OR1K support/reentrancy, runs constructors, registers destructors, optionally initializes UART, calls board init, releases secondary cores, calls `main(0,0,0)`, then exits or loops.

## Dependencies
Depends on `newlib.h`, `or1k-asm.h`, `or1k-sprs.h`, linker symbols `__bss_start` and `end`, board configuration objects, and the OR1K runtime library.

## Integration Points
This is the central integration file tying together board archives, cache setup, exception handling, reentrancy, UART, constructors/destructors, and application entry.

## Risks
Stack placement depends entirely on board memory values. The exception frame size must match `exceptions-asm.S`. Multicore paths use fixed low memory addresses 0x4 and 0x8 as boot/exit coordination variables.

## Test/Build Signals
Build signals include valid vector layout and resolved startup symbols. Runtime signals are boot to `main`, BSS zeroing, constructor/destructor execution, UART init when configured, exception dispatch, and multicore release/exit behavior.
