# Research: sources/rust/library/stdarch/crates/stdarch-gen-arm/src/predicate_forms.rs

## Purpose

`predicate_forms.rs` models ARM predication form expansion for generated intrinsics. It parses predicate-form masks, records zeroing and don't-care behavior, creates zeroing/selection expressions, and performs post-build signature edits for generated variants.

## Important APIs and Data Structures

- `ZeroingMethod` represents either dropping an argument and replacing it with a zero initializer, or selecting zeros into a named operand.
- `DontCareMethod` is `Inferred`, `AsZeroing`, or `AsMerging`.
- `PredicationMethods` stores optional zeroing behavior and don't-care behavior from input specs.
- `PredicateForm` represents generated variants: `Merging`, `DontCare(DontCareMethod)`, and `Zeroing(ZeroingMethod)`.
- `PredicationMask` stores parsed `m`, `x`, and `z` flags and exposes `has_merging()`, `has_dont_care()`, and `has_zeroing()`.
- `PredicateForm::compile_list()` converts a mask plus methods into an ordered list of forms.
- `PredicateForm::post_build()` mutates an `Intrinsic` signature after a form is selected.

## Control Flow

`PredicationMask::from_str()` scans mask bytes, enables `m`, `x`, and `z` flags, rejects unknown letters, and rejects an empty mask. `TryFrom<&WildString>` finds the first predicate-form wildcard in a generated name and extracts its mask.

`PredicateForm::compile_list()` appends a merging form when `m` is present, a don't-care form when `x` is present, and a zeroing form when `z` is present. Don't-care inference chooses `AsZeroing` when zeroing exists and the zeroing method drops an argument; otherwise it chooses `AsMerging`. Zeroing masks require an explicit zeroing method.

`post_build()` applies signature-level consequences after variant construction. Zeroing with `Drop` removes the named argument. Don't-care `AsZeroing` also removes the argument named by the configured zeroing drop method, and errors if that method is unavailable.

## Dependencies

The module depends on `crate::expression::{Expression, FnCall, IdentifierType}` to construct zero initializers and `svsel_*` expressions, `crate::intrinsic::Intrinsic` for signature mutation, `crate::typekinds::{ToRepr, TypeKind}` for type-specific intrinsic names and constants, `crate::wildcards::Wildcard`, and `crate::wildstring::WildString`. It uses `serde` and `serde_with` for YAML/string serialization.

## Integration Points

Predicate-form wildcards are parsed in `wildcards.rs` from names like `_{mask}` and can be discovered in `WildString` names. Generated intrinsic construction can use `compile_list()` to produce form variants, `get_suffix()` to append `_m`, `_x`, or `_z`, and `post_build()` to align signatures with the selected form. Expression helpers produce generated calls to SVE constructors such as `svdup_n_*` and `svsel_*`.

## Risks

Zeroing forms are invalid without a zeroing method, and don't-care `AsZeroing` is invalid unless the input also provides a zeroing drop method. `make_zeroinitializer()` assumes the type has a base type and will panic on custom or unresolved wildcard types. `TryFrom<&WildString>` returns only the first predicate-form wildcard, so malformed names with multiple conflicting predicate wildcards may not be fully diagnosed here. Ordering derives for `ZeroingMethod` intentionally treat all values as equal, which can hide distinctions if ordering is used for deduplication elsewhere.

## Test and Build Signals

There are no local tests in this file. Useful signals are successful serde parsing of predication methods, successful parsing and display round-tripping of non-empty masks, generator errors for missing zeroing methods, and generated signatures that drop or preserve operands according to selected predicate forms. Downstream build failures around missing arguments or wrong suffixes usually point to mismatches between mask, method, and signature mutation.
