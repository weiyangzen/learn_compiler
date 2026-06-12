# Research: sources/rust/compiler/rustc_infer/src/infer/canonical/canonicalizer.rs

## Purpose

This file implements canonicalization: replacing inference variables, placeholders, and selected free regions with canonical bound variables so query keys and responses can be stored and replayed independently of a local inference context.

## Important APIs/Data Structures

Public `InferCtxt` methods are `canonicalize_query`, `canonicalize_response`, and `canonicalize_user_type_annotation`. Internal modes implement `CanonicalizeMode`: `CanonicalizeQueryResponse`, `CanonicalizeUserTypeAnnotation`, `CanonicalizeAllFreeRegions`, and `CanonicalizeFreeRegionsOtherThanStatic`. `Canonicalizer` tracks `var_kinds`, original query values, value-to-bound-var indices, sub-unification roots, universe maps, and canonicalization flags.

## Control Flow

`canonicalize_query` canonicalizes the `ParamEnv` through a cache, then canonicalizes the query value with that base. The `TypeFolder` implementation folds regions, types, predicates, clauses, and consts only when relevant flags are present. Inference variables are opportunistically resolved; unresolved variables become canonical variables. Placeholder universes may be preserved or remapped depending on the mode.

## Dependencies

The file depends on `rustc_middle::ty` folding/flags APIs, `OriginalQueryValues`, `CanonicalVarKind`, `SmallVec`, hash maps, `Idx`, tracing, and inference context variable-resolution methods.

## Integration Points

Canonical query construction and response packaging depend on this file. It feeds `instantiate.rs` and `query_response.rs` by producing `Canonical` values plus mappings back to original inputs.

## Risks

Universe preservation/remapping is subtle and affects soundness. Fresh inference variables are rejected. Small-vector/hash-map switching is performance-sensitive. Query response canonicalization deliberately delays bugs for unexpected leaked regions.

## Test/Build Signals

Signals include canonical query cache behavior, trait solver tests involving universes/placeholders, diagnostics for leaked regions, and performance of repeated canonicalization.
