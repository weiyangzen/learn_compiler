# Research: sources/newlib-cygwin/newlib/libc/stdlib/cxa_atexit.c

## Purpose
`cxa_atexit.c` implements the C++ ABI destructor-registration hook `__cxa_atexit`.

## Important APIs/Data Structures
`__cxa_atexit(void (*fn)(void *), void *arg, void *d)` registers a destructor with an argument and DSO handle. Under `_REENT_SMALL`, it references `__on_exit_args` to force static argument storage linkage.

## Control Flow
In lite-exit builds the function weakly references `__register_exitproc` and returns success if the registry was not linked. Otherwise it casts the destructor to the common storage signature and registers it as `__et_cxa` with its argument and DSO handle.

## Dependencies
It depends on `stddef.h`, `stdlib.h`, `reent.h`, `sys/lock.h`, `atexit.h`, optional `on_exit_args.h`, `_LITE_EXIT`, and `__register_exitproc`.

## Integration Points
C++ runtime startup uses this hook for static object destructors; `__cxa_finalize` later invokes callbacks through `__call_exitprocs`.

## Risks
Lite-exit can intentionally drop destructor registration when the full exit machinery is not linked. Function-pointer casting must stay consistent with `__call_exitprocs` dispatch metadata.

## Test/Build Signals
Tests should cover destructor registration and DSO-filtered finalization, plus lite-exit builds where the registry is weak or absent.
