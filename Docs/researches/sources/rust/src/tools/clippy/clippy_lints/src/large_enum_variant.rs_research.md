# Research: sources/rust/src/tools/clippy/clippy_lints/src/large_enum_variant.rs

## Purpose
This file implements `LARGE_ENUM_VARIANT`, a performance lint that reports enums where one variant is much larger than the next largest variant. The lint points out memory layout overhead and may suggest boxing large fields.

## Important APIs/Data Structures
The pass is `LargeEnumVariant`, configured by `Conf::enum_variant_size_threshold`. It relies on `AdtVariantInfo` for per-variant size and field-size estimates, `approx_ty_size` for enum size labels, and `is_copy`/`maybe_copy` to decide whether boxing suggestions would conflict with `Copy`.

## Control Flow
`check_item` filters to non-macro enums with more than one variant and an ADT type. It computes variant sizes, compares the largest and second largest variants, and lints if the difference exceeds the threshold. The diagnostic labels total enum size, largest variant size, and second-largest variant size. If the enum is not `Copy`-like and the crate is not `no_std`, it suggests boxing enough largest-variant fields, in descending field-size order, to bring the size difference under the threshold. Otherwise it emits help text instead.

## Dependencies
Dependencies include rustc HIR enum items, type information, Clippy type-size utilities, `is_no_std_crate`, source snippets for field types, and multipart diagnostics.

## Integration Points
`lib.rs` registers `LargeEnumVariant::new(conf)` as a late pass. It uses shared Clippy configuration and no separate state.

## Risks
The lint assumes generic type parameters are zero-sized through the approximation utility, so generic enums can produce false positives or weak estimates. Boxing can change ownership, allocation behavior, and `Copy` eligibility, which the diagnostic notes but cannot fully evaluate.

## Test/Build Signals
Tests should cover large tuple/struct variants, no-data second variants, `Copy` enums, no-std crates, generic enums, threshold boundaries, and multipart boxing suggestions. Build signals are successful ADT size analysis and source snippet extraction.
