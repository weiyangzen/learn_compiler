# Research: sources/rust/compiler/rustc_middle/src/ty/significant_drop_order.rs

## Purpose

This file extracts types with potentially significant destructor behavior from a type and maps those types back to source spans. It supports analyses and diagnostics that care about drop order while filtering out known wrapper types whose destructors are trivial or delegated to contained types.

The file focuses on identifying meaningful drop components rather than every syntactic type component. It normalizes and erases regions, queries significant drop types, applies ecosystem-specific filters, deduplicates, and provides destructor span lookup.

## Important APIs and Data Structures

- `true_significant_drop_ty` is a private filter for well-known types whose drop behavior should be ignored or delegated.
- `extract_component_raw` recursively extracts significant drop component types, tracking already-seen types in an `UnordSet<Ty<'tcx>>`.
- `extract_component_with_significant_dtor` is the public deduplicating wrapper returning a `SmallVec<[Ty<'tcx>; 4]>`.
- `ty_dtor_span` returns the relevant `Span` for a type's custom destructor or definition.
- Data structures include `SmallVec` for small component lists, `FxHashSet` for final deduplication, and `UnordSet` for recursion cycle prevention.

## Control Flow

`true_significant_drop_ty` only handles ADTs. It walks the `DefId` parent chain through type namespace and crate-root path data to build a reversed path, converts it to a crate/module/type string slice, and matches known cases. Some types, such as `syn`, `proc_macro2`, task wakers, `tracing::instrument::Instrumented`, and `bytes::Bytes`, return an empty component list because their drops are treated as insignificant. Hashbrown raw table/drain types delegate to generic element type arguments, returning those contained types for further extraction.

`extract_component_raw` first normalizes the input type while erasing regions with `tcx.try_normalize_erasing_regions`, falling back to the original type if normalization fails. It queries `tcx.list_significant_drop_tys` for component candidates. Each candidate is passed through `true_significant_drop_ty`; delegated types recurse if unseen, while non-filtered unseen types are pushed into the output.

`extract_component_with_significant_dtor` calls the raw extractor with a fresh seen set, then retains only the first occurrence of each type using an `FxHashSet`.

`ty_dtor_span` matches `TyKind`. Primitive, pointer/reference, tuple, dyn, alias, inference, slice/array, and similar non-owning or non-defining forms return `None`. ADTs return the `Drop` impl header span if an ADT destructor exists, otherwise the ADT definition span. Closure, coroutine, function definition, coroutine witness/closure, and foreign types return their definition span. Type parameters return `None`.

## Dependencies

The file depends on `TyCtxt` queries such as `try_normalize_erasing_regions`, `list_significant_drop_tys`, `def_key`, `crate_name`, `adt_destructor`, `def_span`, and `parent`. It uses HIR definition path data for path matching, `Span` for diagnostics, `smallvec` for compact return lists, and tracing instrumentation/debug logging.

## Integration Points

The extraction functions integrate with type-based diagnostics or lints that explain significant destructor order. They rely on the `list_significant_drop_tys` query to identify potentially significant drop components, then refine that list with local policy. `ty_dtor_span` links the resulting type-level components back to source locations for notes, labels, or ordering diagnostics.

## Risks

The known-type filter is path-string based and ecosystem-specific. Crate renames, reexports, internal module reshaping, or upstream type changes can make the filter stale. Returning `Some([])` suppresses a type entirely, so incorrect classification can hide meaningful drop behavior. Delegation for hashbrown depends on generic argument order. Normalization fallback means unresolved normalization can leave less precise component types. The recursion seen set prevents cycles, but changes to type identity or normalization can affect deduplication.

## Test and Build Signals

Relevant tests are diagnostics or lints that mention significant destructors, drop order, and spans for `Drop` impls or ADT definitions. UI tests involving known filtered ecosystem types can detect noisy or missing diagnostics. Build exhaustiveness over `TyKind` in `ty_dtor_span` catches new type variants that need span policy.
