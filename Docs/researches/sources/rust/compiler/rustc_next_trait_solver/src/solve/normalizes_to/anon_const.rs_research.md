# Research: sources/rust/compiler/rustc_next_trait_solver/src/solve/normalizes_to/anon_const.rs

## Purpose

This file handles `NormalizesTo` goals for unevaluated anonymous constants. It bridges alias normalization to the eval-context helper that evaluates constants and instantiates the normalization result.

## Important APIs and Data Structures

- `EvalCtxt::normalize_anon_const` is the single entry point.
- Input is a `Goal<I, ty::NormalizesTo<I>>` plus an unevaluated const id.
- It calls `goal.predicate.alias.expect_ct(self.cx())` to recover the `UnevaluatedConst`.
- It delegates to `evaluate_const_and_instantiate_normalizes_to_term`.

## Control Flow

The function does not perform candidate assembly. It extracts the unevaluated const represented by the alias term, then asks the eval context to evaluate that const. If evaluation succeeds, the shared helper instantiates the expected normalization term and returns a canonical response. If evaluation is too generic or requires erased-mode rerun behavior, that helper owns the ambiguity or rerun result.

## Dependencies

This file depends on `normalizes_to/mod.rs` for dispatch and shared instantiate/evaluate helpers, `SolverDelegate` for the eval context bounds, and `rustc_type_ir` alias/normalization data.

## Integration Points

- Called from `EvalCtxt::compute_normalizes_to_goal` when the alias kind is `AliasTermKind::UnevaluatedConst`.
- Shares const-evaluation semantics with projected consts and free const aliases through `evaluate_const_and_instantiate_normalizes_to_term`.
- Its response participates in the same normalizes-to nested-goal uplift behavior implemented in `eval_ctxt/mod.rs`.

## Risks

The `def_id` parameter is present for dispatch shape but unused in the function body. If future behavior needs to distinguish anonymous const ids, this function will need more validation. Const evaluation is intentionally ambiguity-producing for generic cases, so callers must not interpret failure to evaluate as `NoSolution` unless the shared helper does so.

## Test and Build Signals

Tests should cover normalizing an evaluatable anonymous const, a too-generic const that remains ambiguous, and erased-mode paths where const evaluation requests rerun in a non-erased typing mode. Build warnings about unused parameters are suppressed only if project lint settings allow the leading unused convention or other compiler settings accept it.
