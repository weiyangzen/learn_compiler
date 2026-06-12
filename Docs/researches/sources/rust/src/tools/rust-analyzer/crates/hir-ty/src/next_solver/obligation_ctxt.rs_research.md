# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/obligation_ctxt.rs

## Purpose
`ObligationCtxt` is a convenience wrapper around `InferCtxt` plus `FulfillmentCtxt` for code outside body/MIR type checking. It centralizes obligation registration, relation operations, normalization, and final fulfillment checks.

## Important APIs/Data Structures
- `ObligationCtxt<'a, 'db>` stores `infcx` and an internal fulfillment engine.
- Registration APIs include `register_obligation`, `register_obligations`, `register_infer_ok_obligations`, and `register_bound`.
- Relation APIs are `eq`, `sub`, `sup`, `relate`, and `lub`.
- Fulfillment APIs are `try_evaluate_obligations`, `evaluate_obligations_error_on_ambiguity`, and `into_pending_obligations`.
- Normalization APIs forward to `At`: `deeply_normalize`, `structurally_normalize_ty`, `structurally_normalize_const`, and `structurally_normalize_term`.

## Control Flow
Most methods call `infcx.at(cause, param_env)` to perform a relation, receive `InferOk`, then register its obligations into the engine. Evaluation methods delegate to the engine. Structural normalization mutably reuses the same engine so obligations created during normalization are not dropped.

## Dependencies
The file depends on `TraitId`, `rustc_type_ir` traits, next-solver `Const`, `Ty`, `Term`, `TraitRef`, `ParamEnv`, `TypeError`, `InferOk`, and obligation types.

## Integration Points
This wrapper is used by higher-level queries such as specialization checks and TAIT hidden-type merging. It provides a smaller, safer API surface for callers that need solver behavior but do not own a full type-checking context.

## Risks
`into_pending_obligations` consumes the context because later relation calls would otherwise let pending work be ignored; callers need to respect that lifecycle. `register_bound` assumes a trait with only `Self` as a type parameter. Ambiguity policy differs between the two evaluation methods and must be chosen intentionally.

## Test/Build Signals
This file has no unit tests of its own. Its behavior is exercised by solver-backed tests for specialization, opaque hidden types, coercions, and inference diagnostics.
