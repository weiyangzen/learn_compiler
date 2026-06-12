# Research: sources/rust/compiler/rustc_next_trait_solver/src/solve/normalizes_to/mod.rs

## Purpose

This file is the main normalizes-to solver. It dispatches alias normalization by alias kind, implements associated item normalization through candidate assembly, defines how projection assumptions and impls are matched, and supplies builtin associated-type normalization for function traits, async function traits, pointer metadata, futures, iterators, coroutines, discriminants, and field-related projections.

## Important APIs and Data Structures

- Submodules: `anon_const`, `free_alias`, `inherent`, and `opaque_types`.
- `EvalCtxt::compute_normalizes_to_goal` dispatches `NormalizesTo<I>` by `AliasTermKind`.
- `normalize_associated_term` handles projection aliases by first proving the trait goal and then assembling projection candidates.
- `instantiate_normalizes_to_term` and `structurally_instantiate_normalizes_to_term` constrain the expected term.
- Implements `assembly::GoalKind<D>` for `NormalizesTo<I>`.
- Uses `FetchEligibleAssocItemResponse`, `Candidate`, `CandidateSource`, `BuiltinImplSource`, and many solver lang items.

## Control Flow

All normalizes-to goals are expected to have a fully unconstrained expected term. Projection normalization probes an ordinary trait goal to discover candidate sources, optionally rejects incomplete GAT argument inference, then merges candidate responses or treats the alias as rigid.

Assumptions are matched by checking projection item id and argument unifiability, instantiating the assumption binder, equating projection terms, and instantiating the expected term. Impl candidates instantiate the impl trait ref, equate it with the goal trait ref, add impl predicates, evaluate them early to avoid unnecessary associated-item queries, add GAT where clauses, fetch the eligible associated item, translate args if specialization or defaulting changes the defining container, then instantiate the associated type or const value.

Builtin projection candidates synthesize projection predicates for language traits. Some normalize directly from structural type information, such as `Pointee::Metadata`, `Future::Output`, iterator item types from coroutine yields, coroutine return or yield, discriminant kind, async callable futures, and field type info. Unsupported traits panic or return no solution because they do not have associated types.

## Dependencies

The file depends on generic assembly, structural trait helpers, lang item queries, interner metadata methods, const evaluation helpers, and eval-context relation and nested-goal APIs. It is also tightly coupled to typing-mode behavior around coherence and erased associated-item lookup.

## Integration Points

- Called from `EvalCtxt::compute_goal` for `PredicateKind::NormalizesTo`.
- Used indirectly by alias relation, which generates normalizes-to goals to equate aliases and terms.
- `EvalCtxt::evaluate_added_goals_step` special-cases normalizes-to goals to replace the RHS and later equate it structurally.
- Works with proof-tree probing through trait candidate probes, rigid-alias probes, and shadowed environment probing.

## Risks

Associated-item normalization is one of the solver's most subtle paths. Candidate selection must not be biased by the expected term, and missing the unconstrained-term invariant can cause ICEs or incomplete solving. Specialization and missing associated items have different behavior in coherence versus later modes. Builtin projection logic contains several panics for impossible associated types and TODOs for newer language features. Argument translation across impls is complex and can be invalid if target item args are incompatible.

## Test and Build Signals

The file comments reference tests for incomplete GAT inference, normalizes-to cycles, GAT where-clause soundness, hidden specialized associated items, trivial unsized projections in coherence, and pointer metadata overlap. Coverage should include projection from impls, trait defaults, specialization-hidden items, projected consts, all builtin projection lang items, rigid fallback, and coherence ambiguity.
