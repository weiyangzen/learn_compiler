# Research: sources/rust/compiler/rustc_trait_selection/src/error_reporting/traits/call_kind.rs

## Purpose

This file classifies a resolved method call into a diagnostic-friendly `CallKind`. It is shared by diagnostics that need to explain special call forms such as closure calls, operator desugarings, deref coercions, `for` loop iteration, `?`, `try` blocks, and `.await`.

## Important APIs/Data Structures

- `CallDesugaringKind` enumerates high-level syntax desugarings: `ForLoopIntoIter`, `ForLoopNext`, `QuestionBranch`, `QuestionFromResidual`, `TryBlockFromOutput`, and `Await`.
- `CallDesugaringKind::trait_def_id` maps each desugaring to the relevant lang item or diagnostic trait such as `Iterator`, `Try`, `FromResidual`, `IntoIterator`, or `IntoFuture`.
- `CallKind` distinguishes normal method calls, `Fn` trait calls, operator trait calls, and deref coercions.
- `call_kind` is the classification function. It consumes `TyCtxt`, `TypingEnv`, the method `DefId`, generic args, call span, HIR-call marker, and optional receiver identifier.

## Control Flow

`call_kind` first determines whether the method belongs to a trait or trait impl by inspecting the associated item container. If the parent trait is one of the `Fn` family traits, it returns `CallKind::FnCall`. If the call did not originate as a normal HIR method call and the parent trait is an operator lang item, it returns `CallKind::Operator`.

For non-HIR calls to the diagnostic `deref_method`, it normalizes the `Deref::Target` projection in the provided typing environment and tries to resolve the concrete deref impl. If the associated target item is final, it stores the target associated type span, then returns `CallKind::DerefCoercion`.

All remaining cases are `CallKind::Normal`. The function inspects the call span's desugaring kind and method lang item to attach a `CallDesugaringKind` for `for`, `?`, `try`, and `.await` desugarings.

## Dependencies

The file depends on `TyCtxt` associated item queries, lang items and diagnostic items, `Instance::try_resolve`, projection type construction, normalization via `normalize_erasing_regions`, and `specialization_graph::assoc_def` for deref target span recovery.

## Integration Points

The returned `CallKind` is designed for downstream error reporting, especially diagnostics about moved receivers, callable values, non-const calls, operators, implicit deref, and desugared syntax. The desugaring-to-trait mapping lets diagnostics name the trait that a surface construct relies on.

## Risks

The classification depends on span desugaring metadata and lang-item identity. Incorrect `from_hir_call` values can make operators or deref coercions appear as ordinary methods. Deref target span recovery is best-effort and only works when the selected impl item is final and resolvable.

## Test/Build Signals

Good signals include UI tests for closure call errors, operator trait errors, `for` loop iterator diagnostics, `?` conversion diagnostics, `try` block diagnostics, `.await` `IntoFuture` diagnostics, and deref coercion notes. API churn in associated item containers, lang items, or `Instance::try_resolve` would surface as compile failures in this file.
