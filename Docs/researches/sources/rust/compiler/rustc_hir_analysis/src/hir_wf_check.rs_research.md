# Research: sources/rust/compiler/rustc_hir_analysis/src/hir_wf_check.rs

## Purpose

This file provides a diagnostic helper for well-formedness errors. When trait selection has already found a WF predicate failure, `diagnostic_hir_wf_check` re-walks relevant HIR types to recover a more precise `ObligationCause`, usually pointing at the innermost offending type span rather than a broad item span.

## Important APIs and Data Structures

- `diagnostic_hir_wf_check(tcx, (predicate, loc)) -> Option<ObligationCause>` is the only exported function.
- Local visitor `HirWfCheck<'tcx>` stores the target predicate, current best cause and depth, `ItemCtxt`, current `def_id`, and `param_env`.
- It uses `WellFormedLoc` to decide whether the failing predicate comes from an item type or a function parameter/return type.

## Control Flow

The function derives a local `def_id` from `WellFormedLoc`, intentionally emits a delayed bug if called without an existing error, constructs an `ItemCtxt`, and creates a HIR visitor. For each visited `hir::Ty`, the visitor builds a fresh non-body `InferCtxt`, lowers the HIR type through `ItemCtxt`, erases escaping bound regions where possible, registers a `WellFormed` obligation, and evaluates obligations with ambiguity treated as an error.

If an obligation error exactly matches the target predicate, the visitor keeps the cause from the deepest visited type. Trait-object failures inside associated items are rewritten to `DynCompatible` causes for more targeted diagnostics. The starting HIR types are selected from impl items, trait items, aliases, statics, consts, impl headers, fields, foreign statics, generic defaults, anon const defaults, and function inputs or returns.

## Dependencies

The helper depends on HIR visitors, `rustc_infer` for fresh inference contexts, `rustc_trait_selection::traits::ObligationCtxt`, `rustc_middle::ty` folding utilities, and local `collect::ItemCtxt` for HIR type lowering.

## Integration Points

`lib.rs` registers this as the `diagnostic_hir_wf_check` query provider. It is intended only as an error-improvement path after normal WF checking has failed, so successful compilations should not pay this cost.

## Risks

The code is deliberately inefficient and repeats lowering and WF obligation evaluation. It also skips cases with escaping bound vars after erasure, so diagnostics can remain broad for advanced binder cases. Exact predicate equality is sensitive to normalization and recovery behavior. The match on HIR node shapes must stay synchronized with where WF locations are produced.

## Test and Build Signals

Relevant signals are UI tests for WF errors in nested type arguments, impl/trait associated items, function parameter and return types, macros with mixed spans, trait object dyn compatibility, and const-param defaults. A build regression would usually show as a query provider failure, delayed bug, or `bug!("Unexpected ...")` for a new `WellFormedLoc` owner shape.
