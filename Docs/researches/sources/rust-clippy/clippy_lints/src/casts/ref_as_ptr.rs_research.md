# Research: sources/rust-clippy/clippy_lints/src/casts/ref_as_ptr.rs

## Purpose

`ref_as_ptr.rs` implements `REF_AS_PTR`, suggesting `ptr::from_ref` or `ptr::from_mut` for casts from references to raw pointers.

## Important APIs/Data Structures

The entry point is `check(cx, expr, cast_expr, cast_to_hir_ty)`. It uses adjusted source and target types, raw pointer mutability, `std_or_core`, use-site analysis, temporary-value checks, and target type syntax for optional turbofish generation.

## Control Flow

`check` requires the cast operand type to be a reference and the cast result to be a raw pointer. It skips let/static contexts where taking a pointer to a temporary through `&temp as *const _` would otherwise become invalid. It then builds `core/std::ptr::from_ref::<T>(expr)` or `from_mut::<T>(expr)` depending on target mutability.

## Dependencies

Dependencies include Clippy diagnostics, snippets, `Sugg`, expression use-site helpers, temporary checks, std/core path selection, rustc HIR expressions and type syntax, and rustc type APIs.

## Integration Points

The casts dispatcher calls this only if `BORROW_AS_PTR` did not already emit and the MSRV meets `PTR_FROM_REF`, preventing overlapping pointer diagnostics.

## Risks

Risks include temporary lifetime preservation, mutable versus immutable references, and target type inference. The turbofish is omitted when the target pointee is inferred.

## Test/Build Signals

Build signals are successful use of use-site and adjusted-type APIs. Tests should cover shared and mutable references, explicit and inferred target pointees, temporaries in let/static contexts, interaction with `borrow_as_ptr`, std/core paths, and MSRV gating.
