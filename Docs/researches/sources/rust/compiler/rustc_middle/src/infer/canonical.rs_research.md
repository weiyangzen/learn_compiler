# Research: sources/rust/compiler/rustc_middle/src/infer/canonical.rs

## Purpose
This file defines rustc_middle's public canonical-query types and the cache used when canonicalizing `ParamEnv` query inputs during type inference. Canonicalization replaces inference variables, placeholders, and free regions with canonical variables so values can be used as stable query keys, then later instantiated back into the caller context.

## Important APIs/Data Structures
Key aliases bind `rustc_type_ir` canonical forms to `TyCtxt<'tcx>`: `CanonicalQueryInput`, `Canonical`, `CanonicalVarKind`, `CanonicalVarValues`, and `CanonicalVarKinds`. `OriginalQueryValues` preserves the caller-side universe map and original generic arguments, using `SmallVec` for hot-path allocation savings. `QueryResponse` carries canonical result values, region constraints, certainty, opaque type resolutions, and the query-specific result. `QueryRegionConstraints` stores region constraints plus outlives assumptions. `Certainty` distinguishes `Proven` from `Ambiguous`. `CanonicalParamEnvCache` stores canonicalized `ParamEnv` results behind a `Lock<FxHashMap<...>>`.

## Control Flow
`OriginalQueryValues::default` seeds the universe map with `UniverseIndex::ROOT`. `QueryRegionConstraints::is_empty` checks both constraints and assumptions. `Certainty::is_proven` is used by `QueryResponse::is_proven`. `CanonicalParamEnvCache::get_or_insert` returns an empty canonical wrapper immediately if the key has no inference, placeholder, or free-region flags. Otherwise it asserts a clean canonicalization state, looks up the `ParamEnv`, replays canonicalization under debug assertions to validate cache soundness on hits, extends the caller state with cached original values, or computes and stores the canonicalized result on misses.

## Dependencies
The file depends on `rustc_type_ir` for canonical representation, `crate::ty` for `TyCtxt`, type flags, regions, generic args, and param envs, `crate::mir::ConstraintCategory` for region constraint classification, `SmallVec` for compact state vectors, and `rustc_data_structures::sync::Lock` for shared cache mutation.

## Integration Points
Trait solver and inference queries consume `CanonicalQueryInput` and produce `CanonicalQueryResponse`. `CanonicalParamEnvCache` is an inference performance hook used by query setup code that canonicalizes param environments repeatedly. `QueryRegionConstraint` bridges type-inference region predicates with MIR constraint categories and leak-check visibility.

## Risks
The cache assumes `canonicalize_op` is deterministic and cannot capture an `InferCtxt`; the function-pointer signature enforces that constraint. The cached `ParamEnv` key is only safe if it is not resolved through changing inference state. Debug-only replay catches cache unsoundness, but release builds rely on the invariants. Region assumptions are included in emptiness checks, so callers must not treat constraint-free responses as trivially true if assumptions remain.

## Test/Build Signals
Derives for `StableHash`, `TypeFoldable`, and `TypeVisitable` are key build signals because canonical responses must cross query and folding infrastructure. Debug builds exercise cache replay assertions. Tests that instantiate canonical query results, compare ambiguous versus proven responses, or canonicalize repeated `ParamEnv`s would validate behavior.
