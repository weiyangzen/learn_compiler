# Research: sources/uclibc-ng/include/atomic.h

## Purpose
This internal header provides uClibc/glibc-style atomic operation macros and C11-like atomic fallback macros.

## Important APIs/Data Structures
It wraps architecture primitives from `<bits/atomic.h> through size-dispatch macros __atomic_val_bysize and __atomic_bool_bysize. It defines compare-exchange`, `exchange`, `fetch-add`, `increment/decrement`, `min/max`, `bit set`, `and/or`, `memory barriers`, `forced reads`, `and optional compiler-builtin based C11 operations such as atomic_load_acquire`, `atomic_store_release`, `and atomic_compare_exchange_weak_*`.

## Control Flow
Most operations expand to compare-and-swap loops using `do ... while` and `__builtin_expect`. When `USE_ATOMIC_COMPILER_BUILTINS` is set, the flow delegates to GCC/Clang `__atomic_*` builtins with explicit memory orders.

## Dependencies
It depends on `<stdlib.h> for abort`, `architecture-provided <bits/atomic.h>`, `GNU C statement expressions`, `__typeof`, `and possibly compiler __atomic` builtins.

## Integration Points
Threading, dynamic loader, reference counts, and other libc internals use these macros as the atomic abstraction layer across architectures.

## Risks
Unsupported operand sizes abort or cause link errors. Fallback memory-order semantics are sometimes stronger than named relaxed operations, as comments note. Macro arguments must be side-effect safe only where the macro stores them in temporaries.

## Test/Build Signals
Architecture builds validate primitive availability. Runtime/thread tests should exercise CAS, add, barriers, and 32/64-bit paths where supported.
