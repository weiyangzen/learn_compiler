# Research: sources/rust-clippy/clippy_lints/src/ptr/mod.rs

## Purpose
Defines pointer-related lints and dispatches checks for null comparisons, mutable references from immutable references, pointer-argument APIs, and raw pointer equality.

## Important APIs/Data Structures
Declares `CMP_NULL`, `MUT_FROM_REF`, `PTR_ARG`, and `PTR_EQ`. The `Ptr` late lint pass delegates to `cmp_null`, `mut_from_ref`, `ptr_arg`, and `ptr_eq`.

## Control Flow
Trait item hooks inspect declarations without bodies. Body hooks recover the owning item signature and determine whether it is a trait item or inherent/function body before running signature and body-sensitive checks. Expression hooks handle pointer equality comparisons.

## Dependencies
Uses HIR item/body/trait structures, `LateLintPass`, and pointer submodules.

## Integration Points
This is the integration hub for all files under `src/ptr`. It ensures `cmp_null` takes precedence over `ptr_eq` on equality expressions.

## Risks
Parent-node matching is precise; missing a new HIR owner shape could skip lints. Trait-provided methods are routed through body checks to avoid duplicate handling.

## Test/Build Signals
Tests should verify each pointer lint through this pass, trait declarations, provided trait methods, inherent impls, trait impl exclusion for body ptr-arg checks, and null-vs-ptr-eq precedence.
