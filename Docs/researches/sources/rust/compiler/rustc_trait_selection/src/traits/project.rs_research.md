# Research: sources/rust/compiler/rustc_trait_selection/src/traits/project.rs

## Purpose

`project.rs` implements old-solver associated item projection for expressions such as `<T as Trait>::Item`, inherent associated items, callable output projections, coroutine/future/iterator outputs, object projections, and projection-equality obligations. It is responsible for finding a unique projection candidate, confirming that candidate, producing a normalized `ty::Term`, and emitting any nested obligations needed to justify the result.

The file is explicitly old-solver code in key paths: `opt_normalize_projection_term` asserts that the next trait solver is not active. New-solver operation is handled elsewhere through query/type-op adapters.

## Important APIs/Data Structures

- Type aliases:
  - `PolyProjectionObligation<'tcx>` for higher-ranked projection predicates.
  - `ProjectionObligation<'tcx>` for non-higher-ranked projection predicates.
  - `ProjectionTermObligation<'tcx>` for alias-term projection obligations.
- `ProjectionError<'tcx>` distinguishes inherent ambiguity (`TooManyCandidates`) from trait-selection failures.
- `ProjectionCandidate<'tcx>` records the source of a projection answer: `ParamEnv`, `TraitDef`, `Object`, or selected impl/builtin source.
- `ProjectionCandidateSet<'tcx>` enforces projection candidate priority and ambiguity handling.
- `ProjectAndUnifyResult<'tcx>` reports whether a projection equality holds, failed to normalize, recursed, or mismatched.
- `Projected<'tcx>` and `Progress<'tcx>` carry successful projection results and nested obligations.
- Public or cross-module entry points include `poly_project_and_unify_term`, `normalize_projection_term`, `opt_normalize_projection_term`, `normalize_inherent_projection`, `compute_inherent_assoc_term_args`, and `ProjectionCacheKeyExt`.

## Control Flow

Projection equality starts at `poly_project_and_unify_term`, which enters higher-ranked binders as placeholders, calls `project_and_unify_term`, and turns relation errors into `MismatchedProjectionTypes`. `project_and_unify_term` normalizes the projection term, replaces opaque expected terms with inference variables, equates the normalized and expected terms, and returns any generated obligations.

`normalize_projection_term` delegates to `opt_normalize_projection_term`. If normalization is ambiguous or recursive, it creates a fresh inference term and registers a deferred projection obligation via `projection_term_to_infer`. `opt_normalize_projection_term` resolves variables, consults the projection cache, starts an in-progress cache entry, invokes `project`, recursively normalizes projected aliases, deduplicates obligations, and stores normalized, ambiguous, recursive, or error entries back in the cache.

`project` rejects recursion-limit overflow, propagates non-region errors as error terms, and then assembles candidates in strict order: parameter environment, trait definition item bounds, object type projection bounds, and impl/builtin selection. It confirms a single candidate, returns no-progress when no answer exists, maps selection errors to `TraitSelectionError`, and maps multiple possible answers to `TooManyCandidates`.

Confirmation dispatches by candidate source. Param-env, trait-def, and object candidates use `confirm_param_env_candidate`, which instantiates binder variables, normalizes both projection sides when needed, equates them, and appends the associated term's own where-clause obligations. Selected candidates route through `confirm_select_candidate`, which handles user-defined impls, builtin coroutine/future/iterator/async-iterator/callable/async-callable/lang-item projections, and generic builtin traits like `DiscriminantKind`, `Pointee`, and `Field`.

Inherent associated item normalization uses `compute_inherent_assoc_term_args` to infer impl arguments by equating the impl self type with the projection self type, then instantiates the associated item type or const and registers predicates from the associated item.

## Dependencies

- Uses `SelectionContext`, `Selection`, `SelectionError`, `ProjectionCacheEntry`, `ProjectionCacheKey`, `Obligation`, and `PredicateObligations` from surrounding trait-selection infrastructure.
- Uses `rustc_middle::ty` alias terms, generic args, lang items, typing modes, type folding/visiting, and builtin impl sources.
- Uses `specialization_graph::assoc_def` and `translate_args` to map impl selections to associated item definitions under specialization.
- Uses normalization helpers from `crate::traits::normalize` and obligation/equality APIs from `InferCtxt`.
- Uses `InferCtxtExt` evaluation helpers for `Pointee::Metadata` fallback sized checks.

## Integration Points

- Called by old-solver normalization and projection equality handling when resolving associated type/const aliases.
- Feeds and consumes the projection cache stored in the inference context.
- Interacts closely with `traits/select/candidate_assembly.rs`: selection produces `ImplSource` values that this file confirms for projections.
- Lang-item projection confirmation must stay consistent with builtin trait candidate assembly and with utility routines in `traits::util`.
- Inherent associated item handling is used by normalization of `AliasTermKind::InherentTy` and `InherentConst`.
- Associated item own predicates are registered as nested obligations, which fulfillment and evaluation later prove.

## Risks

- Candidate priority is semantically important. Parameter-env candidates intentionally outrank impl candidates; changing this can break projection under where clauses and specialization.
- Recursive projection normalization is cache-sensitive. Incorrect cache state transitions can mask cycles or create endless fresh inference variables.
- Specialization eligibility depends on `TypingMode`; revealing default associated items too early can be unsound for polymorphic code.
- Builtin lang-item projection confirmation contains duplicated knowledge for coroutines, async closures, function traits, `Pointee`, and `Field`; drift from candidate assembly or lang-item definitions risks ICEs or wrong associated outputs.
- Many paths use delayed bugs or error terms for recovery. Treating these as hard errors too early can reduce diagnostic quality or expose existing typeck ordering issues.
- Most code is old-solver specific; accidental use under the next solver would violate assumptions around caching and canonicalization.

## Test/Build Signals

- Projection-cache and recursion behavior is exercised by tests involving lazy normalization cycles and projection recursion.
- Specialization behavior is covered by tests for default associated types and post-analysis projection.
- Builtin projection paths are signaled by tests for async closures, coroutine/future/iterator associated outputs, `Pointee::Metadata`, `DiscriminantKind`, and field-representing types.
- Associated term own where-clause registration is tied to generic associated type tests such as must-prove-where-clauses-on-normalization.
- Compile-time assertions, `span_bug!`, delayed bugs, and tracing instrumentation provide failure signals when candidate confirmation receives an impossible impl source or unexpected lang item.
