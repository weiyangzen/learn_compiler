# Research: sources/rust/compiler/rustc_infer/src/infer/outlives/test_type_match.rs

## Purpose

This file provides a late, syntactic matcher for higher-ranked outlives tests. It is used to decide whether a `VerifyIfEq` or erased outlives predicate can apply to a concrete type when normal inference machinery is no longer available.

## Important APIs/data structures

- `extract_verify_if_eq` matches a `VerifyIfEq { ty, bound }` binder against a test type and returns the instantiated bound region when matching succeeds.
- `can_match_erased_ty` checks whether a type-outlives predicate can syntactically match an erased type.
- `MatchAgainstHigherRankedOutlives` implements `TypeRelation` and maps bound regions in the pattern to actual regions in the value.

## Control flow

`extract_verify_if_eq` asserts no escaping bound vars, relates the pattern type to the test type, then interprets the bound. If the bound is an innermost bound region, it looks up the mapped concrete region; if the bound variable was unconstrained, it escalates to `'static`. Non-bound region bounds are returned directly. The relation implementation structurally relates types/consts, respects definition-site variances for generic args, ignores bivariant args, and binds pattern regions at the current binder depth.

## Dependencies

The file depends on `VerifyIfEq`, `TypeRelation`/`Relate`, `relate::structurally_relate_tys`, `relate_args_with_variances`, `TyCtxt`, `TypeVisitableExt`, and `TypeError`.

## Integration points

`lexical_region_resolve` uses `extract_verify_if_eq` when evaluating `VerifyBound::IfEq`. `for_liveness` uses it when alias bounds include higher-ranked type-outlives clauses. `verify.rs` uses `can_match_erased_ty` to collect applicable environment bounds.

## Risks

The matcher is deliberately syntactic and may return `None` for semantically equal types. That is conservative for verification but can degrade diagnostics or liveness precision. The relation treats `ty::Error` as non-matching rather than universally compatible. Variance handling has an explicit FIXME because it effectively ignores ambient variance and only distinguishes bivariant from non-bivariant contexts.

## Test/build signals

Signals include higher-ranked projection outlives tests, alias liveness tests, and generic bound diagnostics where `VerifyIfEq` must instantiate a bound lifetime from a matched associated type or parameter.
