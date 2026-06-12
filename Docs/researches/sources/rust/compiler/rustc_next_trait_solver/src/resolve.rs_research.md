# Research: sources/rust/compiler/rustc_next_trait_solver/src/resolve.rs

## Purpose

`resolve.rs` implements eager inference-variable resolution for solver values. It replaces type, region, and const inference variables with their resolved values or current root variables before canonicalization or inspection.

## Important APIs and Data Structures

- `eager_resolve_vars(delegate, value)` is the public helper.
- `EagerResolver` is a `TypeFolder` with a delegate and a delayed type cache.
- The folder handles type vars, int vars, float vars, region vars, and const vars through delegate opportunistic resolution methods.

## Control Flow

If the input value has no inference variables, `eager_resolve_vars()` returns it unchanged. Otherwise, `EagerResolver` folds the value. For each inference variable, it asks the delegate for an opportunistically resolved value. If the resolved type or const still contains inference variables and differs from the original, folding recurses into the resolved value. Composite types and predicates are folded only when they still contain inference variables, with a cache for types because the resolver has no mutable semantic state.

## Dependencies

The module depends on `rustc_type_ir` folding, delayed maps, inference kinds, `InferCtxtLike`, `Interner`, and local `SolverDelegate`.

## Integration Points

Canonicalization and proof-tree state construction call eager resolution so canonical values represent current inference roots rather than stale variable aliases. Solver response creation and inspection rely on this to avoid returning values that could have been simplified first.

## Risks

The resolver intentionally performs opportunistic, not final, resolution. If callers assume all inference is solved, they can misinterpret root variables as concrete values. Missing recursive folding after resolving to another infer-containing value would leave stale nested variables. Type caching must only be used because the folder is semantically stateless.

## Test and Build Signals

Signals include canonicalization tests showing resolved roots, nested inference-variable resolution for types and consts, unchanged values when no infer flags are present, and no stale variable aliases in proof-tree canonical states.
