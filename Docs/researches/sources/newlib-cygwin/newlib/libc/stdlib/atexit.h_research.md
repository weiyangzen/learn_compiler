# Research: sources/newlib-cygwin/newlib/libc/stdlib/atexit.h

## Purpose
`atexit.h` declares shared internal types and functions for atexit-like registration and execution.

## Important APIs/Data Structures
It defines `enum __atexit_types` with `__et_atexit`, `__et_onexit`, and `__et_cxa`, and declares `__call_exitprocs(int, void *)` plus `__register_exitproc(int, void (*)(void), void *, void *)`.

## Control Flow
There is no runtime flow; the header provides the contract used by registration wrappers and exit/finalization callers.

## Dependencies
It relies on the struct definitions for `_atexit` and `_on_exit_args` being available through the standard reentrancy headers included by C files that use it.

## Integration Points
`atexit.c`, `__atexit.c`, `__call_atexit.c`, `cxa_atexit.c`, `cxa_finalize.c`, and `exit.c` include this header to share callback type identifiers and prototypes.

## Risks
The function-pointer cast model supports multiple callback signatures through one storage type, so enum/type consistency is critical. The header itself has no include guard in the visible snippet, so repeated inclusion relies on simple declarations remaining compatible.

## Test/Build Signals
Build signals are consistent prototypes across all atexit-related objects and correct enum values used when invoking registered callbacks.
