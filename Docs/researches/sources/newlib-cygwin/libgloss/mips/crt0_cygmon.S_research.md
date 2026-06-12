# Research: sources/newlib-cygwin/libgloss/mips/crt0_cygmon.S

## Purpose
Minimal startup object for applications running under Cygmon, assuming the monitor has already initialized hardware.

## Important APIs/data structures
Defines `_start`, `zerobss`, `init`, and `_exit`. Allocates `__memsize`, `__lstack`, and `__stackbase`. Uses `get_mem_info`, hooks, `atexit`, `main`, and monitor break instruction.

## Control flow
Startup sets GP, clears BSS, uses a temporary stack to call `get_mem_info`, sets SP from returned top-of-memory, runs optional hardware/software hooks, registers destructors, optionally starts profiling, calls `main(0)`, then `exit`. `_exit` performs profiling cleanup and executes `break 5` in a loop.

## Dependencies
Depends on `regs.S`, Cygmon memory syscall glue in `cygmon.c`, and newlib runtime symbols.

## Integration points
Pairs with Cygmon syscall wrappers for I/O and memory sizing.

## Risks
The startup assumes Cygmon monitor semantics for `break 5` and `get_mem_info`. Stack and argument setup are old-ABI oriented and only pass `argc`.

## Test/build signals
Successful linking should resolve `get_mem_info`, hooks weakly or strongly, and `main`. Runtime validation is return to Cygmon after program exit and correct heap/stack separation.
