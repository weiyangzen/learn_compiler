# Research: sources/rust/compiler/rustc_hir_analysis/src/variance/dump.rs

## Purpose

This module emits internal diagnostics that show solved variance values for selected items. It supports compiler debugging and UI tests using rustc-only dump attributes.

## Important APIs and Data Structures

- `format_variances(tcx, def_id) -> String` formats identity generic args paired with `tcx.variances_of(def_id)`.
- `variances(tcx)` scans crate items for dump attributes and emits diagnostics.

## Control Flow

`format_variances` creates a bracketed list like `[T: Covariant, 'a: Contravariant]` by zipping identity generic args with solved variances and trimming the trailing separator. `variances` first handles crate-level `RustcDumpVariancesOfOpaques` by dumping all opaque variances. It then scans item owners with `RustcDumpVariances`, validates that the def kind supports variance dumping, emits a delayed bug for unsupported placements, and otherwise emits a span error containing formatted variances.

## Dependencies

It depends on HIR crate item enumeration, internal attribute lookup through `find_attr!`, `DefKind`, `GenericArgs::identity_for_item`, `tcx.variances_of`, and diagnostics.

## Integration Points

`lib.rs` calls this from `check_crate` only when `rustc_attrs` is enabled. It observes the solved variance query results produced by the variance inference pipeline.

## Risks

This path intentionally emits errors, so it must remain internal-attribute-gated. Supported def kinds must stay synchronized with variance inference; otherwise valid attributes may produce delayed bugs or unsupported items may be dumped incorrectly. Formatting assumes identity args and variance slices line up.

## Test and Build Signals

Direct signals are UI tests with `#[rustc_dump_variances]` and `#[rustc_dump_variances_of_opaques]`. Build signals include successful variance query execution before dumping and no delayed bugs for valid attribute placements.
