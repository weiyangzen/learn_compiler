# Research: sources/rust/compiler/rustc_trait_selection/src/traits/query/evaluate_obligation.rs

## Purpose

`evaluate_obligation.rs` adds convenience methods to `InferCtxt` for answering whether a predicate may or must hold. It bridges old canonical obligation evaluation and next-solver local obligation evaluation, while preserving overflow handling and result precision around regions and opaque types.

## Important APIs/Data Structures

- The `InferCtxtExt<'tcx>` extension trait exposes:
  - `predicate_may_hold`
  - `predicate_may_hold_opaque_types_jank`
  - `goal_may_hold_opaque_types_jank`
  - `predicate_must_hold_considering_regions`
  - `predicate_must_hold_modulo_regions`
  - `evaluate_obligation`
  - `evaluate_obligation_no_overflow`
- `EvaluationResult` encodes success, ambiguity, modulo-regions success, modulo-opaque-types success, and error.
- `OverflowError` distinguishes canonical overflow from true errors.
- `PredicateObligation<'tcx>` is the evaluated old-solver predicate wrapper.
- `Goal<'tcx, ty::Predicate<'tcx>>` is used for next-solver opaque-type-aware evaluation.

## Control Flow

`predicate_may_hold` and the two `predicate_must_hold_*` helpers all call `evaluate_obligation_no_overflow` and project the returned `EvaluationResult` into a boolean.

`evaluate_obligation` chooses by solver mode. With the next solver enabled, it probes the inference context, creates an `ObligationCtxt`, registers the obligation, evaluates obligations with ambiguity treated as errors, and degrades the result to ambiguous, modulo opaques, or modulo regions depending on produced errors and snapshot side effects. With the old solver, it canonicalizes `param_env.and(predicate)` and calls the tcx `evaluate_obligation` query.

`evaluate_obligation_no_overflow` wraps `evaluate_obligation`. For canonical overflow, it reruns evaluation through a local `SelectionContext::evaluate_root_obligation` so standard query-mode overflow reporting can produce the expected diagnostics. True errors become `EvaluatedToErr`.

The opaque-types jank helpers use next-solver-specific `SolverDelegate` logic when the next solver is active and otherwise fall back to ordinary may-hold evaluation.

## Dependencies

- Uses canonicalization via `OriginalQueryValues` and `InferCtxt::canonicalize_query`.
- Uses `ObligationCtxt` for local next-solver evaluation.
- Uses `SelectionContext` for overflow reruns in old query mode.
- Uses `SolverDelegate` and `SolverDelegateEvalExt` for next-solver goal evaluation.
- Uses `rustc_macros::extension` to attach methods to `InferCtxt`.

## Integration Points

- Candidate assembly calls these helpers for fast applicability checks, such as `Pointee::Metadata` and `Field` candidate eligibility.
- Projection logic uses the extension trait through `InferCtxtExt`.
- Old-solver tcx query providers consume the canonicalized obligation generated here.
- Next-solver code avoids tcx canonical query caching and evaluates in the local obligation context.

## Risks

- `predicate_must_hold_considering_regions` can conservatively return false when proving the predicate requires outlives obligations; it is suitable for diagnostics and optimizations, not core soundness decisions.
- Result precision depends on correctly detecting added region constraints or opaque types in the next-solver probe snapshot.
- Overflow rerun assumes standard query mode catches and reports overflow earlier; a repeated canonical overflow is treated as a compiler bug.
- The opaque-type jank path exists for compatibility and should not be generalized without understanding next-solver opaque handling.

## Test/Build Signals

- Trait selection tests involving ambiguity, overflow, region obligations, and opaque types exercise these helpers.
- Candidate assembly regressions can surface when must/may-hold answers change.
- The `span_bug!` in repeated overflow rerun is a strong signal that canonical and local overflow behavior diverged.
