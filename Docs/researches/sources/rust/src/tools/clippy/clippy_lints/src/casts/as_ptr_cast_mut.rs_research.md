# Research: sources/rust/src/tools/clippy/clippy_lints/src/casts/as_ptr_cast_mut.rs

## Purpose
This file implements `AS_PTR_CAST_MUT`, which detects casting the result of an immutable `as_ptr` method to a mutable raw pointer.

## Important APIs/data structures
`pub(super) fn check(cx, expr, cast_expr, cast_to)` looks at raw pointer mutability, method-call syntax, the type-dependent method `DefId`, and the method signature's first parameter.

## Control flow
The check requires the final cast target to be `*mut T`, the immediate operand type to be `*const _`, and the operand to be a zero-argument `.as_ptr()` method call. It confirms that the selected method takes `&self`, obtains the receiver source text, and suggests `.as_mut_ptr()` with `MaybeIncorrect` applicability because not all types expose that method.

## Dependencies
It depends on rustc method resolution, function signatures, raw pointer mutability, `SpanRangeExt`, Clippy's `sym::as_ptr`, and diagnostics.

## Integration points
`casts/mod.rs` invokes this for every explicit cast expression before numeric-only cast checks. It complements pointer mutability lints by focusing on the common `as_ptr() as *mut T` pattern.

## Risks
The lint must avoid matching unrelated methods named `as_ptr` that do not take `&self`; the signature check handles this. The replacement can be unavailable or semantically different for some APIs, so applicability is not machine-applicable.

## Test/build signals
Tests should include Vec/slice-like `as_ptr`, APIs without `as_mut_ptr`, non-method casts, existing `as_mut_ptr`, and immutable final pointers. Build signals include rustc signature API compatibility.
