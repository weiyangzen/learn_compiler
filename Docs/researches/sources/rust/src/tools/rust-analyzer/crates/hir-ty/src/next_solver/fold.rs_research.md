# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/fold.rs

## Purpose
This file provides folding helpers for next-solver types, especially replacement of bound variables inside binders. It implements the Debruijn-aware machinery used when instantiating binders with regions, types, or consts.

## Important APIs and Data Structures
- `BoundVarReplacerDelegate` is the callback interface for replacing `BoundRegion`, `BoundTy`, and `BoundConst`.
- `FnMutDelegate` adapts three closures into a delegate implementation.
- `BoundVarReplacer` is a `TypeFolder` that tracks the current `DebruijnIndex` and replaces only bound variables at the active binder depth.
- `fold_tys` applies a callback after recursively folding every type.
- `DbInterner::instantiate_bound_regions`, `instantiate_bound_regions_uncached`, and `instantiate_bound_regions_with_erased` are convenience APIs for replacing late-bound regions.

## Control Flow
`BoundVarReplacer` shifts `current_index` on binder entry and exit. When it sees a bound type or const at the current index, it asks the delegate for a replacement and shifts that replacement outward to preserve binder depth. Bound regions returned by delegates are expected to use the innermost index and are adjusted back to the current index. The region-only instantiation helpers skip work when no escaping bound variables exist, otherwise they construct a delegate that panics if bound types or consts are encountered.

## Dependencies
The code depends on `rustc_type_ir` folding and visiting traits, `DebruijnIndex`, `BoundVarIndexKind`, `RegionKind`, and local next-solver type aliases such as `Binder`, `Ty`, `Region`, `Const`, and `Predicate`.

## Integration Points
Canonical instantiation and binder instantiation in the inference context reuse this replacement machinery. It is part of the low-level contract that lets rust-analyzer implement rustc-style higher-ranked type handling.

## Risks
Incorrect Debruijn shifting is the highest-risk area and can cause captured variables, leaks across binders, or invalid escaping-bound-var state. Delegates must return stable replacements for each bound variable; the file documents this requirement but cannot enforce it. Region-only helpers intentionally panic on bound types or consts, so callers must choose the correct instantiation API.

## Test and Build Signals
Compiler/type-check failures catch trait signature drift in `rustc_type_ir`. Behavioral signals include failures in higher-ranked trait bounds, late-bound region instantiation, canonical query instantiation, and diagnostics around escaping bound variables.
