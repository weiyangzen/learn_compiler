# Research: sources/musl/src/exit/at_quick_exit.c

## Purpose
Implements registration and execution of quick-exit callbacks in a locked LIFO list.

## Important APIs/Data Structures
The primary C symbols defined here are `__funcs_on_quick_exit`, `at_quick_exit`. Weak aliases visible in the source are none visible in this file. Important compile-time helpers/macros are `COUNT`. The file has 34 source lines, so its build footprint is small within this subset.

## Control Flow
The flow registers callbacks under locks or runs termination stages in order, escalating to raw process exit where required. Notable calls include `exit`.

## Dependencies
Direct includes: `stdlib.h`, `libc.h`, `lock.h`, `fork_impl.h`. It also depends on the internal `libc` state contract. Locking primitives protect shared process state.

## Integration Points
Exports or defines `__funcs_on_quick_exit`, `at_quick_exit` for the corresponding public or hidden libc interface. The report is based only on this assigned source file's visible implementation and include list.

## Risks
Termination code must remain async/failure robust; locks, signal state, and callback ordering can deadlock or skip cleanup if changed casually.

## Test/Build Signals
Run process-level tests for atexit ordering, quick_exit ordering, abort signal behavior, assert output, and raw _Exit status.
