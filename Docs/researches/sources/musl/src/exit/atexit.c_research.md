# Research: sources/musl/src/exit/atexit.c

## Purpose
Implements registration and execution of normal process-exit callbacks, including `__cxa_atexit` and DSO-filtered finalization.

## Important APIs/Data Structures
The primary C symbols defined here are `__funcs_on_exit`, `__cxa_finalize`, `__cxa_atexit`, `call`, `atexit`. Weak aliases visible in the source are none visible in this file. Important compile-time helpers/macros are `malloc`, `calloc`, `realloc`, `free`, `COUNT`. The file has 92 source lines, so its build footprint is medium within this subset.

## Control Flow
The flow registers callbacks under locks or runs termination stages in order, escalating to raw process exit where required. Notable calls include `malloc`, `realloc`, `free`, `exit`.

## Dependencies
Direct includes: `stdlib.h`, `stdint.h`, `libc.h`, `lock.h`, `fork_impl.h`. It also depends on the internal `libc` state contract. Locking primitives protect shared process state.

## Integration Points
Exports or defines `__funcs_on_exit`, `__cxa_finalize`, `__cxa_atexit`, `call`, `atexit` for the corresponding public or hidden libc interface. The report is based only on this assigned source file's visible implementation and include list.

## Risks
Termination code must remain async/failure robust; locks, signal state, and callback ordering can deadlock or skip cleanup if changed casually.

## Test/Build Signals
Run process-level tests for atexit ordering, quick_exit ordering, abort signal behavior, assert output, and raw _Exit status.
