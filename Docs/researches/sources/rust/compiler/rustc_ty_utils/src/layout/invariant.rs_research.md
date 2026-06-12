# Research: sources/rust/compiler/rustc_ty_utils/src/layout/invariant.rs

## Purpose

`layout/invariant.rs` enforces internal sanity checks over computed type layouts. It catches invalid size/alignment relationships, inconsistent ABI representations, broken newtype assumptions, variant-layout mismatches, and niche-encoding inconsistencies.

## Important APIs and Data Structures

- `layout_sanity_check` is the public-in-module entry point called by `layout.rs`.
- Local helpers `non_zst_fields`, `skip_newtypes`, and `check_layout_abi` inspect fields and ABI representations.
- It checks `TyAndLayout`, `LayoutCx`, `BackendRepr`, `FieldsShape`, `Variants`, `TagEncoding`, `Scalar`, and `Size`.

## Control Flow

The function first performs cheap unconditional checks: layout size must be a multiple of ABI alignment and under the target object-size bound. In debug builds it additionally checks that type-level private uninhabitedness implies ABI uninhabitedness, then validates scalar, scalar-pair, SIMD-vector, and memory ABI representations.

For scalar and scalar-pair layouts, the code peels transparent newtypes and verifies that non-ZST fields line up with the declared ABI size, alignment, offset, and backend representation. It then validates variant metadata: empty layouts must be uninhabited, single-variant indices must be legal, niche-encoded variants must be accounted for, and non-empty variants must not exceed the top-level size or have incompatible ABI.

## Dependencies

This module depends on `rustc_abi` layout descriptors, `TyAndLayout` field projection, `LayoutCx` target data, `TyCtxt` type queries such as `variant_range` and discriminants, and `std::assert_matches`.

## Integration Points

It is integrated directly after every successful `layout_of` computation. It acts as a debug and internal-consistency guard for the entire layout query system, especially during compiler development.

## Risks

The expensive checks are gated to debug assertions, so release builds only get the basic size/alignment guards. The newtype-skipping logic intentionally ignores some alignment questions, and scalar-pair checking for enums is skipped because enum ABI layout is complex. Overly strict assertions can break valid targets or layout forms; overly weak checks can allow invalid ABI metadata to propagate.

## Test and Build Signals

Primary signals are debug compiler builds and layout UI tests running without ICEs from sanity checks. Good coverage includes scalar newtypes, scalar-pair newtypes, unions, niche-encoded enums, uninhabited types, zero-sized fields with alignment, SIMD vectors, and DST/newtype combinations.
