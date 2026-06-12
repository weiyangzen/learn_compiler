# Research: sources/newlib-cygwin/libgloss/or1k/impure.c

## Purpose
Initializes newlib reentrancy structures for normal execution and exception context on OR1K.

## Important APIs/Data Structures
Defines `_or1k_impure_ptr`, `_or1k_exception_impure_ptr`, `_or1k_current_impure_ptr`, `_or1k_libc_impure_init`, `_or1k_libc_getreent`, `_or1k_reent`, and `_or1k_reent_init` with scalar or per-core storage depending on `__OR1K_MULTICORE__`.

## Control Flow
Initialization sets up normal `_impure_ptr`, separate exception reentrancy objects, and current pointers. Multicore builds allocate per-core pointer arrays and per-core `_reent` storage via `_sbrk_r`. `_or1k_libc_getreent` returns the currently active pointer, which exception assembly swaps during handler execution.

## Dependencies
Depends on `<reent.h>`, `<string.h>`, `_sbrk_r`, `or1k_coreid`, `or1k_numcores`, and internal OR1K typedefs.

## Integration Points
Integrated by `crt0.S` before constructors and by `exceptions-asm.S` during exception entry/exit.

## Risks
Allocation failures from `_sbrk_r` are not checked. Exception reentrancy depends on assembly and C globals using identical pointer layout.

## Test/Build Signals
Runtime tests should call libc functions from normal code and exception handlers, then verify errno/reentrancy state does not leak between contexts or cores.
