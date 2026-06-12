# Research: sources/rust/compiler/rustc_type_ir/src/relate/combine.rs

## Purpose

This file supplies shared "combine" helpers for concrete relations that can mutate inference state and emit solver obligations. It handles inference variables, alias deferral, const inference, and variance-aware generic arguments before falling back to structural relation.

## Important APIs/data structures

- `PredicateEmittingRelation<Infcx, I>` extends `TypeRelation` with obligation-emission hooks: `span`, `param_env`, `structurally_relate_aliases`, `register_goals`, `register_predicates`, and `register_alias_relate_predicate`.
- `super_combine_tys` combines two types, resolving errors, primitive inference vars, aliases, opaque types, and structural cases.
- `super_combine_consts` combines two consts, handling const variables, unevaluated consts, and structural const relation.
- `combine_ty_args` relates generic arguments by declared variance and emits well-formedness obligations when bivariant arguments leave non-region inference variables unconstrained.

## Control flow

`super_combine_tys` first handles error types and numeric inference variables. Under the next solver, it panics on unexpected late `TyVar`/fresh variables around aliases, and either structurally relates aliases or registers `AliasRelate` depending on `StructurallyRelateAliases`. Non-next-solver opaque aliases are structural outside coherence, but coherence emits an ambiguous predicate because downstream equality may still be possible. Remaining cases call `structurally_relate_tys`.

`super_combine_consts` resolves shallow consts, equates or instantiates const inference variables, and for unevaluated consts under generic const expressions or the next solver either emits `ConstEquate`/`AliasRelate` or structurally relates them. Remaining consts use `structurally_relate_consts`.

`combine_ty_args` zips arguments with variances. Invariant parameters capture `VarianceDiagInfo`, bivariant parameters are skipped for relation but checked for unresolved non-region inference. If such bivariant inference remains, it registers `WellFormed` obligations for both outer types.

## Dependencies

The file depends on `InferCtxtLike` raw inference operations, `TypeRelation` and structural relation helpers from `relate.rs`, `TypeError`, `Goal`, `TypingMode`, `Upcast`, and type-visiting helpers that detect inference variables.

## Integration points

Concrete relations such as `SolverRelating` delegate their `tys` and `consts` hooks here. The emitted predicates flow into the trait solver as nested goals with the relation's `param_env`. Alias relation predicates are the boundary between structural type descent and solver-level normalization/equality reasoning.

## Risks

The behavior is highly mode-dependent. Next-solver paths intentionally panic on states that should have been handled earlier, so changes in inference timing can expose assertions. Coherence treats opaque equality as ambiguous, which is conservative but imprecise. Bivariant generic arguments can leave variables unconstrained unless well-formedness obligations are emitted correctly. Choosing `StructurallyRelateAliases::Yes` outside the narrow intended cases can change alias semantics.

## Test/build signals

Important signals include next-solver alias relation tests, opaque type coherence tests, generic const expression relation tests, bivariant parameter inference regressions, and debug builds that catch unexpected inference-variable states.
