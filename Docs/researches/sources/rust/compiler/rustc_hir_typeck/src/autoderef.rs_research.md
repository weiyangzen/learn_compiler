# Research: sources/rust/compiler/rustc_hir_typeck/src/autoderef.rs

## Purpose

This file provides `FnCtxt` helper methods around the shared autoderef engine. It creates autoderef iterators, resolves overloaded deref operations, and converts autoderef steps into recorded type adjustments.

## Important APIs and Data Structures

- `FnCtxt::autoderef(span, base_ty) -> Autoderef` creates an analysis autoderef iterator for the current parameter environment and body.
- `FnCtxt::try_overloaded_deref` probes overloaded place operations for `Deref`.
- `FnCtxt::adjust_steps` registers obligations and returns `Vec<Adjustment<'tcx>>`.
- `FnCtxt::adjust_steps_as_infer_ok` returns deref adjustments plus obligations without immediately registering them.
- Adjustment forms include `Adjust::Deref`, `DerefAdjustKind::Builtin`, and `DerefAdjustKind::Overloaded(OverloadedDeref { mutbl, span })`.

## Control Flow

`autoderef` constructs `Autoderef::new` with the function context, param env, body id, span, and base type. `adjust_steps_as_infer_ok` reads all autoderef steps, pairs each source step with the next target type or final type, maps overloaded steps through method lookup to discover the output reference mutability, accumulates method obligations, and emits an `Adjustment` for each deref. `adjust_steps` then registers those obligations.

## Dependencies

The file depends on `rustc_hir_analysis::autoderef`, inference `InferOk`, trait obligations, type adjustments from `rustc_middle`, `itertools::zip_eq`, `MethodCallee`, and the local `PlaceOp::Deref` operation.

## Integration Points

Call checking, method lookup, cast diagnostics, and expression adjustment recording use these helpers to turn autoderef analysis into `typeck_results` adjustments. Overloaded deref ties into method probing and trait obligations.

## Risks

The overloaded deref path assumes the selected deref method returns a reference so mutability can be extracted; fallback to builtin avoids immediate failure but could hide unexpected method signatures. Step/target zipping must stay aligned with `Autoderef::steps()` and `final_ty()`. Forgetting to register obligations would make overloaded deref type-check without proving required predicates.

## Test/Build Signals

Signals include method-call and field-access tests involving `Deref`/`DerefMut`, adjustment dumps showing correct deref chains, and no missing obligation errors for overloaded deref. `zip_eq` panics would indicate an internal mismatch in step/target lengths.
