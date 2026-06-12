# Research: sources/rust/compiler/rustc_infer/src/infer/resolve.rs

## Purpose
This file provides type folders that resolve inference variables either opportunistically for intermediate use or fully for final fixup. It bridges mutable inference tables with immutable folded compiler values.

## Important APIs/Data Structures
`OpportunisticVarResolver` deep-resolves known type and const inference variables and caches folded types. `OpportunisticRegionResolver` rewrites region variables to their current unification-table representative or known value. `fully_resolve` runs `FullTypeResolver`, a fallible folder that errors when any type, int, float, or const inference variable remains unresolved.

## Control Flow
The opportunistic type/const resolver skips values with no non-region inference, shallow-resolves the outer node, and recursively folds the result. The region resolver skips values without infer regions and uses `RegionConstraintCollector::opportunistic_resolve_var` for `ReVar`. `fully_resolve` folds a value after inference should be complete; unresolved type, int, float, or const variables are converted into `FixupError`, while region variables are resolved through completed lexical region resolutions.

## Dependencies
The file depends on `rustc_middle::ty` folding and visit predicates, `InferCtxt` shallow resolution APIs, lexical region resolution storage, and `FixupError`/`TyOrConstInferVar` from the parent inference module.

## Integration Points
Diagnostic formatting and normalization can use opportunistic resolution without committing final answers. Final typeck fixup uses `fully_resolve` to ensure no inference placeholders escape into later compiler stages. Projection normalization uses opportunistic region resolution to avoid creating many equivalent predicates.

## Risks
Opportunistic resolution is not a proof of final resolution; callers must not treat it as final. `FullTypeResolver` assumes lexical region resolution has already happened and will panic if region resolution storage is absent. Caching is safe only because the resolver itself has no mutable state beyond the cache.

## Test/Build Signals
Relevant tests include unresolved type variable diagnostics, final typeck fixup errors, projection normalization recursion-limit cases, and borrow-check tests that require final region resolution.
