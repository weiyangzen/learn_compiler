# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/infer/select.rs

## Purpose

This file adapts next-solver proof-tree inspection into a trait selection API. It defines selection errors/results, evaluation result categories, impl-source data, and a proof-tree visitor that extracts a single usable trait candidate when possible.

## Important APIs and Data Structures

- `SelectionError<'db>` represents selection failures such as unimplemented traits, signature mismatch, dyn incompatibility, const evaluation failure, overflow, opaque auto-trait uncertainty, and const-arg type mismatch.
- `EvaluationResult` classifies solver evaluation certainty and ambiguity, with helpers `must_apply_considering_regions`, `must_apply_modulo_regions`, `may_apply`, and `is_stack_dependent`.
- `ImplSource<'db, N>` records selected impl provenance: user-defined impl, param-env bound, or builtin impl.
- `ImplSourceUserDefinedData<'db, N>` carries impl ID, instantiated args, and nested obligations.
- `InferCtxt::select` visits a proof tree for a trait obligation and returns `SelectionResult<'db, Selection<'db>>`.

## Control Flow

`select` creates a `Goal` from the trait obligation and runs the `Select` proof-tree visitor. The visitor gathers candidates with successful results. Zero candidates return `Unimplemented`; one candidate is converted immediately. Multiple candidates are not winnowed if the root result is still maybe. For definite roots, candidates are dropped when another candidate should be preferred, such as lower object/upcasting vtable entries, dyn candidates over conflicting non-dyn candidates, or specializing impls over specialized impls.

`to_selection` rejects candidates with shallow ambiguity, instantiates nested goals for non-final certainty, and maps candidate sources to `ImplSource` variants. Impl candidates additionally instantiate impl args from proof-tree steps.

## Dependencies

The file depends on `rustc_type_ir::solve` candidate/certainty/probe kinds, proof-tree inspection types, `hir_def::TraitId`, next-solver `Goal`, `TraitRef`, `PredicateObligation`, `TraitObligation`, `AnyImplId`, and local `ProofTreeVisitor`/`InspectCandidate`/`InspectGoal`.

## Integration Points

Trait fulfillment and evaluation use these selection outputs to understand where an obligation was satisfied and what nested obligations remain. It is tightly coupled to `inspect.rs`, which provides candidate extraction and instantiation. Specialization checks delegate to `DbInterner::impl_specializes`.

## Risks

The winnowing logic is intentionally more limited than the old solver and can return `Ok(None)` in polymorphic contexts. Selection assumes `CoherenceUnknowable` candidates should not be assembled. Candidate-source preferences are subtle and encode compatibility with old solver behavior and known dyn `Any` unsoundness. Panics occur if non-trait probe kinds are converted into selections.

## Test and Build Signals

Signals include trait selection for user impls, param bounds, and builtin impls; ambiguity returning `Ok(None)` instead of choosing incorrectly; specialization choosing the more specialized impl; object/upcasting ordering matching old solver expectations; and nested obligations being instantiated for maybe candidates.
