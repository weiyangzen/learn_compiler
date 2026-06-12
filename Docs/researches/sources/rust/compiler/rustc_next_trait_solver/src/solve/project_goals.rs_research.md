# Research: sources/rust/compiler/rustc_next_trait_solver/src/solve/project_goals.rs

## Purpose

This file implements legacy-style projection predicate solving by lowering projection equality into alias relation. A projection goal holds when the projection term is equal to the expected term.

## Important APIs and Data Structures

- `EvalCtxt::compute_projection_goal` is the only function.
- Input predicate is `ProjectionPredicate<I>`, containing `projection_term` and `term`.
- Creates `PredicateKind::AliasRelate(projection_term, term, AliasRelationDirection::Equate)`.
- Adds the lowered goal with `GoalSource::TypeRelating`.

## Control Flow

The function converts the projection term to a generic term, constructs an alias-relation predicate equating it with the expected term, adds that as a nested type-relating goal, and then evaluates nested goals to make a certain canonical response. All substantive normalization and equality work is delegated to alias relation and normalizes-to solving.

## Dependencies

This file depends on `EvalCtxt` nested-goal management and response construction, `rustc_type_ir` projection and alias relation types, and `SolverDelegate` only for generic eval-context bounds.

## Integration Points

- Called from `EvalCtxt::compute_goal` for `ClauseKind::Projection`.
- Bridges old projection clauses to the newer alias-relation based solver path.
- Tags the generated goal as `GoalSource::TypeRelating`, making it an inductive/unproductive step for cycle handling in `step_kind_for_source`.

## Risks

The correctness of projection solving is fully delegated to alias relation. The main local risk is the source tag: changing it would affect cycle handling. Since the function always starts with shallow certainty yes, any failure or ambiguity must come from the nested alias-relation goal.

## Test and Build Signals

Projection tests should observe the same behavior as alias equality normalization. Useful cases include successful associated type equality, ambiguous projections, recursive projection cycles, and failure when the expected term cannot equal the projection. Build signals are straightforward because the file has one narrow lowering path.
