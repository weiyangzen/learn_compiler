# Research: sources/rust/compiler/rustc_type_ir/src/relate.rs

## Purpose

This file defines the generic machinery for relating two type-IR values. It abstracts equality/subtyping-like operations behind `TypeRelation`, provides the `Relate` trait for IR nodes, and implements structural relation for function signatures, aliases, trait refs, existential projections, types, constants, binders, and predicates.

## Important APIs/data structures

- `RelateResult<I, T>` is `Result<T, TypeError<I>>`.
- `StructurallyRelateAliases` controls whether aliases are opened structurally or deferred to alias relation predicates.
- `VarianceDiagInfo<I>` records diagnostic context for variance changes, especially invariant generic arguments.
- `TypeRelation<I>` supplies overridable hooks: `tys`, `regions`, `consts`, `binders`, `relate_ty_args`, and `relate_with_variance`.
- `Relate<I>` is implemented by copyable, foldable type-IR values that know how to relate themselves.
- `relate_args_invariantly` and `relate_args_with_variances` handle generic argument lists.
- `structurally_relate_tys` and `structurally_relate_consts` are the main structural descent helpers.

## Control flow

Callers invoke `TypeRelation::relate`, which dispatches to a `Relate` implementation. Composite structures recursively call relation hooks, changing variance where needed. Function inputs are related contravariantly and outputs covariantly. Alias and trait references first check that definition IDs match, then relate arguments invariantly or with declared variances.

`structurally_relate_tys` pattern-matches on both type kinds. It rejects inference and bound types because callers must handle them before structural descent. Matching ADTs, closures, coroutine types, function definitions, references, raw pointers, arrays, tuples, function pointers, aliases, pattern types, and unsafe binders recursively relate their parts. Sort, mutability, argument-count, tuple-size, and projection mismatches become `TypeError` variants.

`structurally_relate_consts` optionally expands abstract consts for generic const expressions, rejects unhandled inference consts, compares parameter/placeholder/value consts, relates unevaluated const arguments when definitions match, and descends into const expressions.

## Dependencies

The file depends on the shared type IR (`TyKind`, `ConstKind`, `FnSig`, `AliasTy`, `TraitRef`, `Binder`, constructors on `Ty` and `Const`), `TypeError`/`ExpectedFound`, `Interner`, `Mutability`, folding traits, and tracing.

## Integration points

`relate/combine.rs` and `relate/solver_relating.rs` build concrete relations on top of these hooks. Region-constraint matching also reuses structural relation through a custom `TypeRelation`. Compiler inference contexts provide semantics for inference variables, region constraints, and alias deferral while this file provides reusable structural traversal.

## Risks

Structural relation intentionally panics on inference or bound variables, so concrete relations must resolve or handle those before calling it. Alias behavior is subtle: using structural alias relation in the wrong context can bypass solver obligations, while deferring too much can leave necessary predicates. Variance handling affects soundness for references, raw pointers, function inputs, and generic arguments. Const relation contains documented hacks for unevaluated consts and generic const expressions.

## Test/build signals

Useful signals include type mismatch diagnostics, subtyping tests for references and function pointers, generic argument variance tests, alias/projection relation tests under the next solver, const generic equality tests, and debug builds that exercise assertions in const unevaluated relation.
