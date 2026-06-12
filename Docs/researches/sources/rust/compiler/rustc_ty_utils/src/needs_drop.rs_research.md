# Research: sources/rust/compiler/rustc_ty_utils/src/needs_drop.rs

## Purpose

`needs_drop.rs` determines whether a type may require drop glue, async drop glue, or significant drop. It also computes transitive ADT component lists that require drop and exposes these as compiler queries.

## Important APIs and Data Structures

- Query providers: `needs_drop_raw`, `needs_async_drop_raw`, `has_significant_drop_raw`, `adt_drop_tys`, `adt_async_drop_tys`, `adt_significant_drop_tys`, and `list_significant_drop_tys`.
- `NeedsDropTypes` is an iterator over drop-relevant component types, with cycle tracking and recursion-limit handling.
- `DtorType` distinguishes significant from insignificant destructors.
- `drop_tys_helper` centralizes traversal and ADT component logic.
- Filters `filter_array_elements` and `filter_array_elements_async` avoid over-counting arrays whose elements do not actually need drop.

## Control Flow

The raw queries build a destructor-classification closure and call `drop_tys_helper`, then test whether the resulting iterator yields any relevant component. `NeedsDropTypes::next` pops a worklist, checks recursion limits, asks `needs_drop_components`, and then either returns an always-drop component, skips `Copy` components, descends into closures/coroutine closures, handles coroutines conservatively or exhaustively, unwraps unsafe binders, normalizes ADT field components, or yields unresolved aliases/params/placeholders for the caller.

ADT handling treats `ManuallyDrop` and unions as no-drop containers, treats significant destructors as always requiring drop, treats insignificant destructors as dependent on generic args, and otherwise traverses fields. Query-level ADT helpers cache transitive field results where safe and avoid query cycles for significant-drop traversal.

## Dependencies

The file depends on `needs_drop_components`, `AlwaysRequiresDrop`, `TyCtxt` normalization, ADT metadata, MIR coroutine witnesses, HIR attributes such as `rustc_insignificant_dtor`, recursion limits, `FxHashSet`, and local diagnostics `NeedsDropOverflow`.

## Integration Points

The queries are consumed by instance resolution for drop glue, borrow checking for coroutine witness liveness, codegen decisions, MIR construction, and diagnostics or analyses that care about significant destructors.

## Risks

The conservative behavior for params, aliases, dynamic/foreign types, and coroutines affects both soundness and false positives. Recursion-limit overflow emits an error and returns an always-drop component. The `exhaustive` flag changes both yielded results and coroutine treatment, which is called out as a potential footgun. Insignificant destructor attributes must be used carefully because they alter what is considered significant for lints and analyses.

## Test and Build Signals

Signals include passing drop-glue, async-drop, `ManuallyDrop`, union, generic array, closure, coroutine, significant destructor, and recursion-limit tests. Debug logs from `needs_drop_components` and no unexpected query cycles in ADT drop queries are additional build-time indicators.
