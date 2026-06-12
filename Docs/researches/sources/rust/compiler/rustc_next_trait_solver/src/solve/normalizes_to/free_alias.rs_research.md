# Research: sources/rust/compiler/rustc_next_trait_solver/src/solve/normalizes_to/free_alias.rs

## Purpose

This file computes `NormalizesTo` goals for free aliases: lazy type aliases and type-alias-impl-trait style free alias terms. Free aliases are treated as non-ambiguous definitions whose own predicates must hold before their right-hand side is used.

## Important APIs and Data Structures

- `EvalCtxt::normalize_free_alias` is the single entry point.
- Uses `AliasTermKind::FreeTy` and `AliasTermKind::FreeConst`.
- Adds `cx.predicates_of(free_alias.def_id())` as nested goals.
- Uses `type_of`, `const_of_item`, or `evaluate_const_and_instantiate_normalizes_to_term` depending on alias kind.

## Control Flow

The function first adds the free alias's predicates as `GoalSource::Misc` obligations instantiated with the alias args. It then matches the alias kind. Free type aliases normalize to `cx.type_of(def_id).instantiate(args)`. Type-level free consts normalize through `cx.const_of_item`. Other free consts are represented as unevaluated consts and delegated to const evaluation. For direct type or type-const cases, the computed term is equated with the normalizes-to expected term, and nested goals are evaluated to form a certain response.

## Dependencies

The file depends on delegate-backed interner queries for predicates and alias definitions. It uses `Unnormalized::skip_norm_wip` consistently with the rest of the solver when creating predicate goals from item metadata.

## Integration Points

- Called by `compute_normalizes_to_goal` for `FreeTy` and `FreeConst` alias kinds.
- Feeds nested goals into the eval context, where alias replacement and cycle handling can add further normalization work.
- Shares const evaluation behavior with anonymous const and projected const normalization.

## Risks

The module assumes free aliases are never ambiguous at the candidate-selection level. Ambiguity can still arise from where clauses or const evaluation. Incorrectly tagging predicates as `GoalSource::Misc` affects cycle handling; future semantics might need more precise sources if alias predicates become productive or unproductive in a specific way.

## Test and Build Signals

Coverage should include free type aliases with predicates, free type const aliases, unevaluated free const aliases, and failing where clauses. Build signals include exhaustive matching over alias kinds and correct use of `skip_norm_wip` for metadata predicates.
