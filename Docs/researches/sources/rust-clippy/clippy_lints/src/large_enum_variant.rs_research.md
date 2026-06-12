# Research: sources/rust-clippy/clippy_lints/src/large_enum_variant.rs

## Purpose
`large_enum_variant.rs` implements `LARGE_ENUM_VARIANT`. It reports enums where the largest variant is much larger than the second-largest, because every enum value pays for the largest variant's layout.

## Important APIs/data structures
`LargeEnumVariant` stores `maximum_size_difference_allowed` from `Conf.enum_variant_size_threshold`. It uses `AdtVariantInfo` to rank variants by size, `approx_ty_size` for enum size labeling, and `maybe_copy` to detect generic cases that may still be `Copy`.

## Control flow
`check_item` filters to non-macro enum items with more than one variant. It obtains the enum ADT type and variant size data. If the largest-minus-second-largest size difference exceeds the threshold, the diagnostic labels the enum, largest variant, and second-largest variant. If the enum is not `Copy` or maybe `Copy` and the crate has `std`, it suggests boxing enough large fields from the largest variant to get under the threshold; otherwise it emits help only.

## Dependencies
The lint depends on type layout approximation utilities, copy detection, no-std detection, HIR enum fields, source snippets, and multipart diagnostics.

## Integration points
`lib.rs` registers `LargeEnumVariant::new(conf)` as a late pass. It shares size-threshold configuration patterns with other performance lints.

## Risks
Generic parameters are approximated as zero-sized, so false positives are documented. Boxing suggestions can change `Copy` semantics, allocation behavior, and performance distribution, so applicability is conservative.

## Test/build signals
Tests should cover threshold boundaries, multi-field variants, zero-data variants, `Copy` enums, no-std crates, generic enums, macro expansions, and suggestion selection. Build risks include `AdtVariantInfo` and layout utility changes.
