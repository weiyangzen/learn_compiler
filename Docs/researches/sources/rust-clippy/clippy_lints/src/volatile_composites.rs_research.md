# Research: sources/rust-clippy/clippy_lints/src/volatile_composites.rs

## Purpose

`volatile_composites.rs` implements the `VOLATILE_COMPOSITES` nursery lint. It warns when volatile reads or writes operate on composite types whose generated load/store behavior is less well-defined than primitive volatile access.

## Important APIs and Data Structures

- `VolatileComposites` is a `LateLintPass`.
- `is_volatile_safe_ty()` is the top-level predicate for accepted volatile types.
- Helper predicates allow primitives, thin pointers/references, zero-sized types, payload-free `repr` enums, SIMD structs with safe element type, transparent structs with one non-ZST safe field, and generic types.
- `report_volatile_safe()` emits the lint when the pointee type is not accepted.

## Control Flow

`check_expr()` handles method calls named `read_volatile` or `write_volatile` on raw pointers or `NonNull`, and function calls to `std::ptr::{read,write}_volatile`. For each, it extracts the pointee type and asks `is_volatile_safe_ty()`. Unsafe composite types produce a diagnostic on the volatile call.

## Dependencies

The lint depends on Clippy diagnostic helpers, diagnostic names for volatile functions and `NonNull`, rustc type/layout APIs, ADT representation metadata, SIMD type inspection, and type parameter detection.

## Integration Points

It runs after type checking and integrates with both method-call and free-function volatile APIs. It uses layout checks to identify ZSTs and transparent field shapes.

## Risks

Volatile safety is partly platform and compiler-codegen dependent, so the predicate is conservative and policy-driven. Generic types are allowed to avoid noisy diagnostics but can hide unsafe concrete instantiations. Representation rules for SIMD or transparent types may evolve.

## Test and Build Signals

Tests should cover primitive pointers, raw pointers to structs, `NonNull<T>`, free `ptr::read_volatile`/`write_volatile`, ZSTs, transparent wrappers, payload-free repr enums, SIMD structs, generics, and composite structs. Build signals include layout, repr, and diagnostic name API stability.
