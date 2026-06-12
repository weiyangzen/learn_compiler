# Research: sources/rust/compiler/rustc_type_ir/src/binder.rs

## Purpose

`binder.rs` defines higher-ranked and early-bound binder infrastructure for the type IR. It represents bound regions/types/consts, placeholders, canonical versus normal bound-variable indexing, and the machinery for instantiating early-bound generic parameters with generic arguments.

## Important APIs and Data Structures

- `Binder<I, T>` stores a value plus late-bound variable kinds.
- `EarlyBinder<I, T>` marks values that must be instantiated with early-bound generic args before ordinary use.
- `ValidateBoundVars` debug-validates that bound vars match declared kinds.
- `ArgFolder` performs early-bound substitution and shifts escaping vars through nested binders.
- Iterator adapters include `IterInstantiated`, `IterInstantiatedCopied`, `IterIdentityCopied`, and `EarlyBinderIter`.
- Bound/placeholder types include `BoundVarIndexKind`, `Placeholder`, `BoundRegionKind`, `BoundTyKind`, `BoundVariableKind`, `BoundRegion`, `BoundTy`, `BoundConst`, and placeholder aliases for regions/types/consts.

## Control Flow

`Binder::dummy` asserts that a value has no escaping bound vars, while `bind_with_vars`, `map_bound`, and `try_map_bound` validate bound-var declarations in debug builds. Binder folding and visiting route through folder/visitor binder hooks. `no_bound_vars` unwraps only values that contain no escaping bound vars.

`EarlyBinder::instantiate` avoids folding when no args exist, otherwise creates `ArgFolder`. The folder replaces early param regions, types, and consts from the provided generic args, panicking on wrong kind or out-of-range indices. When substitution happens inside nested binders, it shifts escaping bound vars or regions by the number of binders passed.

The bottom half defines the identity and debug behavior for bound variable kinds and placeholders, including universe updates and lookup of placeholder const types from `ConstArgHasType` clauses in a param env.

## Dependencies

The file depends on type folding/visiting traits, `Interner`, `UniverseIndex`, `DebruijnIndex`, `Unnormalized`, `SsoHashSet`, derive macros, optional rustc serialization/stable hashing, and tracing instrumentation.

## Integration Points

Binder APIs are foundational for trait solving, higher-ranked trait bounds, canonicalization, function signatures, generic predicates, early-bound item substitution, and any code that manipulates type IR under binders.

## Risks

`skip_binder` and `EarlyBinder::skip_binder` are explicitly dangerous when values reference bound variables or params. Incorrect de Bruijn shifting during substitution can misbind lifetimes under nested function binders. `ValidateBoundVars` only runs in debug builds. Placeholder const type lookup panics when the param env is missing or duplicates `ConstArgHasType`, so upstream construction must be correct.

## Test and Build Signals

Signals include higher-ranked trait bound tests, generic alias instantiation with nested binders, canonicalization tests using canonical bound vars, placeholder universe tests, const generic placeholder typing, debug builds without bound-var validation panics, and no regressions in trait solver behavior.
