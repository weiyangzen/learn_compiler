# Research: sources/rust-clippy/clippy_lints/src/mutex_atomic.rs

## Purpose
Implements `MUTEX_ATOMIC` and `MUTEX_INTEGER`, warning when `Mutex<T>` wraps a bool, integer, or mutable raw pointer that could be represented by a standard atomic type.

## Important APIs/Data Structures
`Mutex` is the lint pass. `TypeAscriptionKind` distinguishes required type annotations for statics from optional local annotations. `get_atomic_name` maps eligible `Ty` values to atomic type names, excluding unsupported 128-bit atomics and immutable raw pointers.

## Control Flow
The pass checks static items and local let statements, avoiding expansions and focusing on definitions rather than all uses. `check_expr` verifies the expression's type is `Mutex<Param>`, maps the parameter to an atomic type, and emits either `MUTEX_INTEGER` for non-pointer integer types other than platform-sized categories or `MUTEX_ATOMIC` otherwise. If the initializer is `Mutex::new(arg)`, it suggests replacing the expression and required/optional type ascription; otherwise it emits help.

## Dependencies
The lint depends on rustc HIR items, let statements, type checking, Clippy `ty_from_hir_ty`, source span extension utilities, `Sugg`, and diagnostic item recognition for `Mutex`.

## Integration Points
It is registered as one pass containing both lint statics. It integrates with source suggestions for statics and locals differently because statics require explicit type ascription.

## Risks
The lint cannot know whether a mutex is paired with a `Condvar` or used for critical-section semantics rather than atomic storage. Atomic integer availability may vary by target for some widths. Suggestions are `MaybeIncorrect`.

## Test/Build Signals
Tests should cover local and static mutexes, bools, signed/unsigned integers, `usize`/`isize`, raw pointers, unsupported 128-bit integers, non-atomic inner types, type annotation removal, `Mutex::new` versus other constructors, and macro expansions.
