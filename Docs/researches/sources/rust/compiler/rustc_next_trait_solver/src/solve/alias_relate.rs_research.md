# Research: sources/rust/compiler/rustc_next_trait_solver/src/solve/alias_relate.rs

## Purpose

`alias_relate.rs` implements the `AliasRelate` solver goal used for deferred alias relation and lazy normalization. It relates two terms by first structurally normalizing aliases and then applying the appropriate structural or rigid-alias relation.

## Important APIs and Data Structures

- `EvalCtxt::compute_alias_relate_goal()` is the main entry point.
- The goal predicate is `(lhs, rhs, AliasRelationDirection)`.
- It adds `NormalizesTo` subgoals through `GoalSource::TypeRelating`.
- It returns `QueryResultOrRerunNonErased`.

## Control Flow

The function checks that at least one side is an alias or error. For each alias side, it creates a fresh term inference variable of the same kind and adds a `NormalizesTo { alias, term }` goal. It records an ambiguous canonical-response inspection step so the alias-relate operation is visible as a candidate even if added goal evaluation later fails.

After evaluating normalization goals, it resolves both sides as much as possible. Equate goals use invariant variance, while subtype goals use covariance. Non-alias terms are structurally related directly. A rigid alias against a non-alias calls `relate_rigid_alias_non_alias()`, with contravariant variance when the alias is on the right. Two rigid aliases are related structurally.

## Dependencies

The file depends on `rustc_type_ir` alias terms, `NormalizesTo`, relation direction and variance, solve result types, tracing, `SolverDelegate`, and the `EvalCtxt` relation/normalization methods.

## Integration Points

Alias relation is used by the solver when equating or subtyping terms that may include projections, opaque aliases, inherent aliases, or free aliases. It connects lazy normalization goals to the general relation engine and feeds canonical responses back to candidate evaluation.

## Risks

The goal assumes alias-relate predicates are well formed; the debug assertion permits error terms for coroutine stalled predicate writeback. Incorrect variance handling would break subtyping. Skipping the normalization probe could hide failed candidates from inspection. Rigid alias handling must agree with the broader alias-relating strategy to avoid normalizing aliases that should stay rigid.

## Test and Build Signals

Signals include next-solver tests for associated type equality/subtyping, opaque and rigid aliases, deferred alias relation, ambiguous normalization, coroutine stalled predicates containing errors, and trace/proof-tree output showing alias-relate candidates.
