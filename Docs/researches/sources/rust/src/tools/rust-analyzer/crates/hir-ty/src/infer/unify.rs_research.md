# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/infer/unify.rs

## Purpose
This file contains rust-analyzer's local unification and inference-table support for `hir-ty`. It provides public probes for whether two canonical types can unify, wraps the next-solver inference context in `InferenceTable`, tracks pending trait obligations and diagnostics, and performs final writeback by resolving inference variables into concrete fallback or error forms.

## Important APIs/data structures
- `could_unify` and `could_unify_deeply` instantiate canonical type pairs, equate them, and then differ in how strictly they evaluate obligations: ambiguity is tolerated by the former and rejected by the latter.
- `InferenceTable<'db>` owns `InferCtxt`, `FulfillmentCtxt`, `ParamEnv`, diverging type variables, and accumulated `NextSolverError`s.
- `NestedObligationsForSelfTy` is a `ProofTreeVisitor` used to discover pending obligations that are stalled on a specific type variable.
- `resolve_completely::WriteBackCtxt` consumes an `InferenceTable` plus diagnostics and resolves all remaining inference variables for persisted inference results.
- `resolve_completely::Resolver` and `DiagnoseInferVars` are type folders that normalize terms, replace unresolved regions with error regions, emit `TypeMustBeKnown`, and replace unresolved type/const inference variables with error/default types.

## Control flow
Unification probes build a `DbInterner` for the target crate, create a post-analysis inference context, instantiate the canonical pair, call `At::eq`, register emitted obligations, then ask an `ObligationCtxt` to evaluate them. Normal inference clients create `InferenceTable::new`, allocate type/const/int/float/region variables through forwarding helpers, register trait and well-formedness obligations, occasionally call `select_obligations_where_possible`, and use snapshots for speculative checks.

For finalization, `WriteBackCtxt::resolve_completely_with_default` first resolves variables already known to the inference context, then folds the value with `Resolver`. The resolver may deeply normalize types/consts, records nested goals for future handling, and delegates unresolved-variable diagnostics to `DiagnoseInferVars`. `resolve_diagnostics` drains trait solver errors into `InferenceDiagnostic::SolverDiagnostic`, resolves diagnostic payloads, and drops diagnostics whose receiver/found type already contains a non-lifetime error.

## Dependencies
The file depends heavily on `crate::next_solver` types and inference utilities: canonical values, predicates, goals, `InferCtxt`, obligations, fulfillment, proof-tree inspection, and normalization. It also depends on `hir_def` IDs for owners and traits, `base_db::Crate`, `rustc_type_ir` folding/visiting traits, `smallvec`, `thin_vec`, and `rustc_hash::FxHashSet`.

## Integration points
`InferenceTable` is the central mutable inference object used by the broader `infer` module and by lowering paths that need infer vars through `TyLoweringInferVarsCtx`. The public `could_unify` functions are re-exported from `lib.rs` for callers outside this module. Writeback produces the final diagnostics and error-state bit that become part of `InferenceResult`.

## Risks
Obligation probing uses a deliberately shallow proof-tree depth, so nested self-type obligations may be missed in unusual cases. Some writeback TODOs are explicit, especially nested goals from normalization. Dummy spans suppress diagnostics, so callers that allocate variables with dummy spans can hide useful errors. Deep normalization during writeback can add solver errors late, and unresolved int/float fallback is assumed to have happened before writeback.

## Test/build signals
There are no tests in this file. Build coverage comes from compiling `hir-ty` against the next-solver APIs. Behavioral coverage is indirect through inference, diagnostics, coercion, trait, and method-resolution tests in the crate that exercise unification, obligation selection, and unresolved inference variable reporting.
