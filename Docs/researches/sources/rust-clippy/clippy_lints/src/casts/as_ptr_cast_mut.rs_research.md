# Research: sources/rust-clippy/clippy_lints/src/casts/as_ptr_cast_mut.rs

## Purpose

`as_ptr_cast_mut.rs` implements `AS_PTR_CAST_MUT`, detecting a shared `as_ptr()` result cast to a mutable raw pointer.

## Important APIs/Data Structures

The entry point is `check(cx, expr, cast_expr, cast_to)`. It inspects raw pointer mutability, method-call syntax, the method's type-dependent `DefId`, and the function signature receiver type.

## Control Flow

`check` requires a cast to `*mut T` from an expression whose type is a const raw pointer. It then recognizes a zero-argument method named `as_ptr` whose first parameter is an immutable reference. If the receiver source text is available, it suggests `receiver.as_mut_ptr()` with maybe-incorrect applicability because such a method may not exist.

## Dependencies

Dependencies include Clippy diagnostics and source helpers, rustc HIR expressions, type and mutability APIs, symbols, and the parent lint constant.

## Integration Points

The casts dispatcher calls this for every explicit `as` cast before numeric-specific checks. It relies on type checking to avoid matching unrelated method names incorrectly.

## Risks

Risks include custom APIs where `as_mut_ptr` is unavailable or semantically different. The lint is nursery-level and marks the suggestion maybe incorrect to reflect that uncertainty.

## Test/Build Signals

Build signals are successful type-dependent method signature access. Tests should cover Vec-like `as_ptr() as *mut T`, custom methods without `as_mut_ptr`, non-pointer casts, already mutable pointer sources, and block-wrapped method calls.
