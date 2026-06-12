# Research: sources/rust/compiler/rustc_next_trait_solver/src/solve/normalizes_to/inherent.rs

## Purpose

This file computes `NormalizesTo` goals for inherent associated types and constants. HIR type lowering has already selected the relevant inherent impl, so normalization can instantiate that impl, equate the self type, add predicates, and use the associated item definition directly.

## Important APIs and Data Structures

- `EvalCtxt::normalize_inherent_associated_term` is the entry point.
- Uses `I::InherentAssocTermId`, `AliasTermKind::InherentTy`, and `AliasTermKind::InherentConst`.
- Uses `cx.inherent_alias_term_parent`, `fresh_args_for_item`, `rebase_inherent_args_onto_impl`, `type_of`, and `const_of_item`.
- Adds predicates from `cx.predicates_of(def_id.into())`.

## Control Flow

The function obtains the parent inherent impl, creates fresh impl args, and equates the alias self type with the instantiated impl self type. It rebases inherent alias args onto the impl args. It then adds predicates for the inherent associated item, instantiated with those rebased args, as nested `GoalSource::Misc` obligations.

For inherent associated types, it instantiates `type_of(def_id)` with the rebased args. For type-level inherent consts, it instantiates `const_of_item`. Non-type inherent associated const references currently panic because such references are expected to be blocked before this point. The computed term is used to instantiate the normalizes-to expected term, then nested goals are evaluated to make a certain response.

## Dependencies

The file depends on the eval context for fresh args, equality, nested goals, and response construction. It depends on the interner for inherent alias metadata and item definitions.

## Integration Points

- Called from `compute_normalizes_to_goal` for `InherentTy` and `InherentConst` aliases.
- Uses normal solver equality, so impl self matching can emit further nested type-relating goals.
- Participates in the same normalizes-to RHS handling and nested-goal processing as projection normalization.

## Risks

A FIXME notes that impl predicates and associated-item predicates are both tagged as `GoalSource::Misc`; more precise tagging could be needed for coinductive cycle semantics. The inherent associated const path contains an intentional panic for references that should have been blocked. Generic argument representation for inherent associated consts is explicitly unsettled in comments.

## Test and Build Signals

Tests should cover successful inherent associated type normalization, self-type mismatch failure, predicates on the impl or associated item, type-level inherent const normalization, and rejection paths for unsupported inherent associated const references. Build signals include correct rebasing of inherent args onto impl args.
