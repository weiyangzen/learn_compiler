# Research: sources/rust/compiler/rustc_const_eval/src/util/compare_types.rs

## Purpose

`compare_types.rs` provides small wrappers for relating and subtyping rustc types under a typing environment.

## Important APIs/Data Structures

- `sub_types` checks whether one type is a subtype of another.
- `relate_types` runs an arbitrary `TypeRelation` over two types.
- Both helpers create an inference context from `TyCtxt` and `TypingEnv` and return `Result<(), NoSolution>`.

## Control Flow

`sub_types` delegates to `relate_types` with a closure that calls `InferCtxt::sub`. `relate_types` builds an inference context, invokes the supplied relation, and only succeeds if both the relation and `resolve_regions` succeed for the provided environment.

## Dependencies

The file depends on `rustc_infer::infer::TyCtxtInferExt`, `TypeRelation`, `NoSolution`, `ObligationCause`, `CRATE_DEF_ID`, and `rustc_middle::ty` typing environments.

## Integration Points

These utilities are re-exported by `util/mod.rs` for const-eval code needing local type relation checks without repeating inference-context setup.

## Risks

The helpers use a dummy obligation cause and `CRATE_DEF_ID` for region resolution, so they are appropriate for internal yes/no checks rather than rich diagnostics. Ambiguous or region-invalid relations collapse to `NoSolution`.

## Test/Build Signals

Signals are build-time API compatibility with `rustc_infer` and tests that exercise subtype/relate behavior indirectly through const-eval checks and validation.
