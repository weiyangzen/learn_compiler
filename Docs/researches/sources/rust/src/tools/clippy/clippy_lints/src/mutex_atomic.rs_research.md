# Research: sources/rust/src/tools/clippy/clippy_lints/src/mutex_atomic.rs

## Purpose
Implements `MUTEX_ATOMIC` and `MUTEX_INTEGER`, suggesting atomics instead of `Mutex<T>` for bools, integers, and mutable raw pointers.

## Important APIs/Data Structures
`TypeAscriptionKind` distinguishes required static type ascriptions from optional local annotations. `check_expr` identifies `Mutex<T>` and maps `T` to an atomic type through `get_atomic_name`.

## Control Flow
The pass checks static items and local let initializers rather than all uses. For `Mutex::new(arg)`, it builds multipart suggestions replacing the constructor and either replacing required type annotations or removing optional ones. Otherwise, it emits help. Integer mutexes use `MUTEX_INTEGER`; bool, usize/isize, and mutable raw pointer cases use `MUTEX_ATOMIC`.

## Dependencies
Uses HIR items/locals, type checking, type conversion from HIR types, source span extension, `Sugg`, diagnostic item names, integer and pointer type metadata, and diagnostics.

## Integration Points
Registered as `Mutex` late pass over `MUTEX_ATOMIC` and `MUTEX_INTEGER`.

## Risks
Atomic semantics are not equivalent to mutex semantics. The lint cannot detect coordination with `Condvar` or lock-based critical sections. Platform availability excludes 128-bit atomics.

## Test/Build Signals
Tests should cover statics, locals with and without type annotations, `Mutex::new`, non-constructor initializers, bools, each integer size, usize/isize classification, raw pointers, immutable raw pointers, 128-bit integers, and Condvar-adjacent patterns.
