# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/infer/resolve.rs

## Purpose

This file defines folders for resolving or erasing inference variables in next-solver terms. One folder opportunistically replaces known type and const variables with their resolved values, and another replaces any remaining inference variables with error placeholders.

## Important APIs and Data Structures

- `OpportunisticVarResolver<'a, 'db>` holds an `InferCtxt` and a delayed cache from input types to resolved types.
- `OpportunisticVarResolver::new` constructs the resolver.
- Its `TypeFolder` impl folds types via `shallow_resolve` and consts via `shallow_resolve_const`, recursing through nested structure.
- `ReplaceInferWithError<'db>` stores a `DbInterner` and replaces unresolved infer types, consts, and region vars with error values.
- `ReplaceInferWithError::new` constructs the error-replacing folder.

## Control Flow

`OpportunisticVarResolver::fold_ty` first skips types that have no non-region inference variables. It then checks its cache, shallow-resolves the type, recursively folds the resolved value, and stores the result. `fold_const` follows the same pattern without a cache. `ReplaceInferWithError` skips values without inference; if the current type or const is itself an inference variable, it returns `Ty::new_error` or `Const::new_error`, otherwise it recursively folds. Region variables become `Region::error`.

## Dependencies

The file depends on `rustc_type_ir` folder traits, `DelayedMap`, `TypeVisitableExt`, and inherent type/const helpers. It uses local `InferCtxt`, `DbInterner`, `Ty`, `Const`, `Region`, and `ErrorGuaranteed`.

## Integration Points

The opportunistic resolver is used by inference and diagnostics when a best-effort resolved view is needed without requiring full inference completion. Error replacement is useful at fallback or error-recovery boundaries where unresolved variables must not escape into later typed representations.

## Risks

Opportunistic resolution is not a final solver pass; variables that are merely constrained but not assigned remain unresolved. The type cache assumes the folder has no additional mutable semantic state, which is true currently. Replacing all inference with generic errors can hide useful diagnostic detail if applied too early.

## Test and Build Signals

Signals include resolved diagnostic output for known inference variables, no changes to values without inference flags, recursive resolution through nested type/const structures, and final fallback paths producing error types/consts/regions instead of leaking inference variables.
