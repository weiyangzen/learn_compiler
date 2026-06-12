# Research: sources/rust/src/tools/clippy/clippy_lints/src/swap_ptr_to_ref.rs

## Purpose

Implements the suspicious `SWAP_PTR_TO_REF` lint, warning when `core::mem::swap` receives references derived from raw pointer dereferences.

## Important APIs/Data Structures

`is_ptr_to_ref` detects expressions of the form `&mut *ptr` where the dereferenced expression has raw pointer type, and optionally returns the pointer span for a replacement suggestion.

## Control Flow

`check_expr` matches calls to the `mem_swap` diagnostic item with two arguments, checks both arguments for pointer-to-reference conversion, and if either came from a pointer, emits a diagnostic suggesting `core::ptr::swap(ptr1, ptr2)` when usable spans are available.

## Dependencies

Depends on HIR call and address-of/unary-deref expressions, type checking for raw pointers, syntax-context matching, `mem_swap` diagnostic item resolution, snippets, and diagnostics.

## Integration Points

Integrates with unsafe pointer APIs by preferring `ptr::swap`, which has semantics for possibly overlapping raw-pointer-derived locations that `mem::swap` references cannot guarantee.

## Risks

The lint only catches direct `&mut *ptr` forms. Span availability across macro contexts controls whether a machine suggestion is emitted. It does not prove actual overlap; it warns because the construction allows overlap UB.

## Test/Build Signals

Tests should cover one or both arguments from raw pointers, non-pointer references, macro contexts with no suggestion, fully qualified and imported `mem::swap`, and generated `core::ptr::swap` code.
