# Research: sources/rust-clippy/clippy_lints/src/casts/zero_ptr.rs

## Purpose
This file implements the `ZERO_PTR` cast sub-lint. It detects `0 as *const T` and `0 as *mut T` patterns and suggests `ptr::null::<T>()` or `ptr::null_mut::<T>()`.

## Important APIs and Data Structures
- `check(cx, expr, from, to, msrv)` is the entry point called by the parent casts lint after a cast is recognized.
- It inspects `TyKind::Ptr` on the target HIR type and `Mutability` to choose between `ptr::null` and `ptr::null_mut`.
- It uses `Msrv` and `msrvs::PTR_NULL` to avoid suggestions in const contexts before the relevant API is available.

## Control Flow
The check requires the target type to be a pointer, the source expression to be the integer literal zero, and either a non-const context or sufficient MSRV. It also requires `std_or_core(cx)` so the suggestion can use the available crate path. If the pointee type is inferred, the suggestion omits turbofish arguments. Otherwise, it extracts the pointee type source text and emits a machine-applicable replacement.

## Dependencies
The file depends on `clippy_utils` for diagnostics, integer literal detection, const-context detection, MSRV handling, source extraction, and choosing `std` versus `core`. It uses rustc HIR `Expr`, `Ty`, `TyKind`, and `Mutability`.

## Integration Points
This helper is part of the broader `casts` lint module and imports `ZERO_PTR` from its parent. The parent pass provides the cast expression, the source expression, the target HIR type, and the configured MSRV.

## Risks
The suggestion depends on being able to recover the target pointee type text. It intentionally returns without linting if source text is unavailable. Const-context behavior is MSRV-sensitive, so stale MSRV data can produce suggestions that do not compile for older configured versions.

## Test and Build Signals
Tests should cover mutable and immutable raw pointers, inferred pointee types, explicit pointee types, const contexts below and above `ptr::null` MSRV, and `core`-only crates. Build signals are mainly rustc HIR type shape changes and `clippy_utils::msrvs` updates.
