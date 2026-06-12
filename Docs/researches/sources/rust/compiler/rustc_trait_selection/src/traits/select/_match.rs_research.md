# Research: sources/rust/compiler/rustc_trait_selection/src/traits/select/_match.rs

## Purpose

`_match.rs` defines `MatchAgainstFreshVars`, a lightweight structural relation used to test whether one type could match another type whose inference variables have been freshened. It is an approximation for candidate rejection: failure means unification would fail, while success only means unification might succeed.

## Important APIs/Data Structures

- `MatchAgainstFreshVars<'tcx>` stores `TyCtxt<'tcx>`.
- `MatchAgainstFreshVars::new(tcx)` constructs the relation.
- Implements `TypeRelation<TyCtxt<'tcx>>` for:
  - generic argument relation
  - variance-insensitive relation
  - regions
  - types
  - consts
  - binders
- Uses `TypeError::Sorts` and `TypeError::ConstMismatch` for negative answers.

## Control Flow

The relation ignores regions by always accepting the left region. For types, exact equality succeeds. A fresh inference type on the right side accepts any left type. Non-fresh inference variables on either side cause a sort mismatch. Error types propagate as error types. All other cases use `structurally_relate_tys`.

For consts, exact equality succeeds. A fresh inference const on the right accepts any left const. Non-fresh inference consts on either side cause a const mismatch. Other consts are structurally related.

Binders are handled by relating skipped-binder contents and rebinding the left binder. Generic arguments are related invariantly, and explicit variance is ignored by routing through ordinary relation.

## Dependencies

- Uses `rustc_infer::infer::relate` structural relation helpers.
- Uses rustc-middle `Ty`, `Const`, `InferConst`, `ExpectedFound`, and `TypeError`.
- Used by selection code that needs an effect-free match test against freshened impl or obligation shapes.

## Integration Points

- Candidate selection can use this relation for approximate matching without mutating inference state.
- Complements fast-reject and probe-based matching: it is stronger than pure shape checks but weaker than full unification.
- Binder handling supports higher-ranked shapes in trait matching.

## Risks

- The relation is intentionally approximate. A successful match is not proof of applicability because repeated fresh variables and side constraints are not tracked.
- Ignoring regions is appropriate for this applicability test but would be unsound for a real subtyping or equality relation.
- Treating any right-side fresh variable as a wildcard relies on callers freshening only the side intended to be pattern-like.

## Test/Build Signals

- Trait selection and candidate rejection tests involving freshened impl headers exercise this relation indirectly.
- False negatives would reject valid candidates; false positives usually produce extra candidates that later confirmation must reject.
- Build failures around `TypeRelation` methods signal trait API drift.
