# Research: sources/rust/compiler/rustc_trait_selection/src/traits/const_evaluatable.rs

## Purpose

This file checks whether constants used at the type level are evaluatable. It handles both concrete constants and polymorphic/generic constant expressions by consulting abstract const representations and `ConstEvaluatable` bounds in the current parameter environment.

## Important APIs/data structures

- `is_const_evaluatable` is the public checker. It returns `Ok(())` for evaluatable constants and `NotConstEvaluatable` variants for inference, generic parameter, and evaluation errors.
- `satisfied_from_param_env` searches `param_env.caller_bounds()` for a matching `ConstEvaluatable` predicate and proves equality with the queried const through an `ObligationCtxt`.
- The local `Visitor` inside `satisfied_from_param_env` traverses abstract const subtrees so a const can be accepted when it is a subtree of a larger declared evaluatable expression.
- It uses `EvaluateConstErr` from `traits::mod.rs` to classify CTFE and generic/infer failures.

## Control flow

`is_const_evaluatable` expands abstract consts and immediately accepts constants that are already values, parameters, placeholders, bounds, or errors. Inference constants are rejected as `MentionsInfer`. With `generic_const_exprs`, it first tries to prove the expanded constant from the parameter environment, except for anonymous constants. If no bound proves it and the const still mentions non-region inference or parameters, it returns the corresponding `NotConstEvaluatable` variant. Otherwise it evaluates unevaluated constants via `try_evaluate_const`.

With `min_generic_const_args`, the file performs a sanity CTFE call and accepts, because generic consts should be checked elsewhere. Without either feature, it only accepts unevaluated constants that can be evaluated directly; generic or inference arguments produce `MentionsParam` or `MentionsInfer`. There is a special nightly diagnostic for foreign generic const expressions from crates using `generic_const_exprs`.

`satisfied_from_param_env` probes each `ConstEvaluatable` caller bound. It expands abstract consts, recursively visits expression constants, attempts equality between candidate subconsts and the queried const, and accepts only if there is a single consistent matching candidate.

## Dependencies

The file depends on `rustc_middle::ty` const kinds and abstract const support, `InferCtxt` equality/probing, `ObligationCtxt` fulfillment, `DefKind` classification, diagnostics, and `try_evaluate_const` from the trait module root.

## Integration points

Old-solver fulfillment invokes this file when processing `ClauseKind::ConstEvaluatable`. The result is converted into `SelectionError::NotConstEvaluatable` or into a stalled obligation if inference variables remain. Normalization and parameter-environment handling in `mod.rs` also rely on consistent `EvaluateConstErr` classification.

## Risks

Generic const expression support is feature-sensitive and intentionally incomplete for `ConstKind::Expr` evaluation. Matching subtrees from the parameter environment can become incorrect if new const forms introduce nested generic arguments not traversed by the current visitor. The file contains delayed-bug paths for cases where CTFE fails without a user-facing error, so diagnostic regressions are possible.

## Test/build signals

Useful signals include UI tests for `generic_const_exprs`, `min_generic_const_args`, `ConstEvaluatable` bounds, unevaluated anonymous constants, inference-variable const obligations, and foreign generic const diagnostics. CTFE error reporting tests should confirm `EvaluationFailure` and invalid const-param-type paths.
