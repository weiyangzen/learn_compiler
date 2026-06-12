# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/infer/canonical/instantiate.rs

## Purpose
This file instantiates canonical values and canonical query responses back into an inference context. It replaces canonical bound variables with concrete generic arguments, maps universes, propagates region constraints, and unifies query-result values with original query inputs.

## Important APIs and Data Structures
- `CanonicalExt` adds `instantiate` and `instantiate_projected` to `Canonical`.
- `instantiate_value` applies `CanonicalVarValues` to an arbitrary foldable value.
- `CanonicalInstantiator` replaces canonical bound types, regions, consts, predicates, and clauses.
- `InferCtxt::make_query_response_ignoring_pending_obligations` packages responses without pending obligations.
- `instantiate_query_response_and_region_obligations`, `query_response_instantiation`, `query_response_instantiation_guess`, and `unify_canonical_vars` are the response application pipeline.

## Control Flow
Simple canonical instantiation first replaces escaping bound vars via `FnMutDelegate`, then folds remaining canonical-bound variables with `CanonicalInstantiator`. Query response instantiation creates universe mappings for response universes, guesses result arguments from direct canonical-variable occurrences in the response's `var_values`, falls back to fresh variables/placeholders when needed, carries new opaque type constraints back as equality obligations, and then unifies original query values with instantiated response values. Outlives constraints and assumptions from the response are instantiated and registered in the caller context.

## Dependencies
The file depends on canonical types from `rustc_type_ir`, local `Canonical`, `CanonicalVarValues`, `QueryResponse`, `OriginalQueryValues`, `OpaqueTypeStorageEntries`, `ParamEnv`, `PredicateObligations`, binder replacement helpers, and inference relation APIs through `InferCtxt::at`.

## Integration Points
This is the inverse of `canonicalizer.rs` and is central to solver query execution. It integrates with opaque type storage, region constraints, and obligation generation, so query answers can affect the caller's inference state.

## Risks
The "guess" optimization is intentionally heuristic and must always be followed by unification. Incorrect universe mapping can let placeholders escape or make fresh variables unable to name required regions. Opaque type equality is generated instead of blindly storing hidden types; changing that behavior risks unconstrained or self-referential hidden types. Kind mismatches in canonical variables panic.

## Test and Build Signals
Important signals include canonical query result application, region outlives propagation, placeholder-heavy queries, associated type normalization, opaque type constraints in nested queries, and tests where query response values require additional equality obligations.
