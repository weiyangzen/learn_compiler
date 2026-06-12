# Research: sources/rust/compiler/rustc_passes/src/check_export.rs

## Purpose
This file implements collection and validation of items marked exportable for stable dynamic library interfaces. It identifies exportable items from `#[export_stable]` attributes or exportable modules, validates exported functions and data types, and computes a stable source-order index for exportable inherent impls.

## Important APIs/Data Structures
- `ExportableItemCollector<'tcx>` walks HIR and builds an `FxIndexSet<DefId>` of exportable items.
- `ExportableItemsChecker<'tcx, 'a>` validates collected items after collection.
- `TypeVisitor` for `ExportableItemsChecker` rejects non-exportable or unstable nested interface types.
- `exportable_items_provider_local` is the query provider for exportable items.
- `ImplsOrderVisitor<'tcx>` and `stable_order_of_exportable_impls` compute stable ordering for exportable inherent impls.
- Diagnostics are emitted through `UnexportableItem` variants.

## Control Flow
`exportable_items_provider_local` returns an empty list unless the crate is an `Sdylib` or an sdylib interface build. Otherwise it walks the top-level module with `ExportableItemCollector`. Modules and inherent impls can put the collector into an exportable context; public items in that context or explicitly marked public items are inserted. Uses are resolved to present local items. Wrong-site attributes, private export-marked items, foreign items, and trait items are diagnosed.

After collection, `ExportableItemsChecker` validates each item. Functions must be non-generic, use an `extern "C"` ABI, and have input and return types whose nested user-defined types are also exportable. ADTs must have a representation that inhibits field reordering and all fields must be public. The type visitor allows primitive scalars and local or external exportable ADTs, recursively checks ADT fields, and rejects many unstable or non-ABI-stable type forms. A second provider walks HIR to assign source-order indexes to exportable inherent impls.

## Dependencies
The file depends on HIR visitors, definition kinds and IDs, effective visibility and privacy levels, middle type APIs, crate type configuration, ABI classification through `ExternAbi`, ordered data structures `FxIndexSet` and `FxIndexMap`, and local export diagnostics.

## Integration Points
The providers installed by `provide` expose `exportable_items` and `stable_order_of_exportable_impls` through the query system. The pass consumes `ExportStable` attributes, effective visibility, type queries, normalized function signatures, HIR function declarations for spans, and `tcx.is_exportable` for external definitions. Its results feed stable ABI export decisions and stable impl disambiguation during symbol handling.

## Risks
The collector and checker rely on effective visibility being available and accurate. Re-export handling only adds local present items, so external or ambiguous use targets are intentionally ignored. The type visitor has a conservative allowlist; new ABI-stable type forms must be explicitly added. ADT validation currently requires public fields and stable representation but notes future support for hash-based unsafe stable ABI syntax. Stable impl ordering depends on HIR traversal matching source order.

## Test/Build Signals
Behavior should be validated with sdylib interface tests covering explicit `#[export_stable]`, module-scoped exportability, private item diagnostics, wrong-site diagnostics, generic and non-`extern "C"` function rejection, nested type rejection, repr requirements, private field rejection, re-exports, and stable impl ordering. Build signals include successful provider registration and type visitor compilation against current `TyKind` variants.
