# Research: sources/rust/src/tools/clippy/clippy_lints/src/ptr/mut_from_ref.rs

## Purpose
Detects functions that can return a mutable reference tied to the same lifetime as an immutable input reference, a pattern that can be unsound when unsafe code is involved.

## Important APIs/Data Structures
`check` analyzes a `FnSig` and optional body. `LifetimeVisitor` and `get_lifetimes` collect lifetimes from reference types and generic arguments, annotating whether each occurrence is shared, mutable, or neither.

## Control Flow
The checker examines returned reference lifetimes that are mutable. For each returned lifetime, it gathers matching input lifetime occurrences; if all matching input occurrences are immutable references, at least one exists, and the function is unsafe or contains unsafe blocks when a body is available, it emits `MUT_FROM_REF` with notes on the immutable inputs.

## Dependencies
Uses rustc HIR function signatures, named bound variable lookup, `contains_unsafe_block`, `MultiSpan`, and HIR visitors.

## Integration Points
Called from `Ptr::check_trait_item` for bodyless trait methods and from `Ptr::check_body` for functions/methods with bodies.

## Risks
The lint is conservative: it suppresses cases with mutable inputs or lifetime occurrences inside generic arguments where safety may differ. It can still flag allocator-like APIs that are intentionally safe by construction.

## Test/Build Signals
Tests should cover unsafe functions, unsafe blocks, bodyless trait methods, mutable input suppression, generic lifetime occurrences, multiple spans, and safe-body suppression.
