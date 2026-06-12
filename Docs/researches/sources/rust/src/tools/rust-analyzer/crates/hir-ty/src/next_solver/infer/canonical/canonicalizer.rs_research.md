# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/infer/canonical/canonicalizer.rs

## Purpose
This file canonicalizes inference-context values into `Canonical` values that can be used as query keys or query responses. It replaces unresolved inference variables, placeholders, and sometimes free regions with canonical bound variables while recording the original values.

## Important APIs and Data Structures
- `OriginalQueryValues` stores the caller universe map and original generic arguments replaced during canonicalization.
- `InferCtxt::canonicalize_query`, `canonicalize_response`, and `canonicalize_user_type_annotation` select canonicalization modes.
- `CanonicalizeMode` controls free-region handling and universe preservation.
- `Canonicalizer` is the `TypeFolder` that performs replacement and tracks canonical variables, original values, lookup indexes, sub-unification roots, and binder depth.

## Control Flow
Canonicalization computes the type flags that require folding and returns early when no relevant flags are present. During folding, unresolved type and const variables are resolved to roots, opportunistically probed, and either recursively folded if known or replaced with canonical variables if unknown. Free regions are handled according to mode: query canonicalization canonicalizes all of them in the root universe; response canonicalization preserves normal free regions but canonicalizes region vars and placeholders; user annotations preserve user-expressible regions and canonicalize region vars. After folding, the variable list is universe-canonicalized so canonical universes are dense.

## Dependencies
The code depends on `rustc_type_ir` flags, inference variable kinds, placeholders, `UniverseIndex`, folding traits, `smallvec`, `rustc_hash::FxHashMap`, and local next-solver canonical types, regions, constants, and inference context APIs.

## Integration Points
Solver queries use `canonicalize_query` before caching/evaluating. Query responses use `canonicalize_response` before being returned to callers. The `OriginalQueryValues` produced here is consumed by `instantiate.rs` to map query results back into the caller context.

## Risks
Universe handling is delicate. Query mode intentionally collapses universes to root for caching, while response mode preserves universes; mixing the modes can cause leak-check or placeholder naming bugs. The small-vector/hash-map dual path must keep `variables`, `var_values`, and `indices` synchronized. Fresh inference variables and canonical bound variables are rejected with panics because they indicate an invalid canonicalization phase.

## Test and Build Signals
Look for regressions in canonical query caching, higher-ranked goals, placeholder handling, subtyping between inference variables, canonical response instantiation, and cases with many inference variables that force the `SmallVec` spill path.
