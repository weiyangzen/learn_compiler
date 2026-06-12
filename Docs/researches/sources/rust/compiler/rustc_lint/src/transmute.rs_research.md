# Research: sources/rust/compiler/rustc_lint/src/transmute.rs

## Purpose

This file defines the `CheckTransmutes` late lint pass for selected unsafe `std::mem::transmute` patterns. It covers pointer-to-integer transmutes in const contexts, transmutes that have clearer standard-library alternatives, and integer-to-pointer transmutes that create pointers without provenance.

## Important APIs and Data Structures

- `PTR_TO_INTEGER_TRANSMUTE_IN_CONSTS`: warns when a raw pointer is transmuted to an integer in a const fn or associated const.
- `UNNECESSARY_TRANSMUTES`: warns when transmute can be replaced by byte conversion, bit conversion, integer signedness casts, `char` conversion APIs, or boolean conversion.
- `INTEGER_TO_PTR_TRANSMUTES`: warns on integer to raw/reference pointer transmutes except literal zero and zero-sized pointees.
- `CheckTransmutes`: `LateLintPass` that recognizes calls to the intrinsic `transmute`.
- `UndefinedTransmuteLint`: diagnostic type for const pointer-to-integer UB.
- `IntegerToPtrTransmutesSuggestion`: imported diagnostic payload for `with_exposed_provenance`, `as_ref`, and `as_mut` style suggestions.

## Control Flow

`check_expr` filters to one-argument call expressions whose callee resolves to the intrinsic function named `transmute`. It then obtains the enclosing body const context and the call's source and destination generic argument types.

The pass calls three helpers:

- `check_ptr_transmute_in_const` checks only const fns and associated consts, then emits if `src.is_raw_ptr()` and `dst.is_integral()`.
- `check_unnecessary_transmute` matches source and destination type pairs and emits machine-applicable multipart suggestions for safer APIs such as `from_ne_bytes`, `to_ne_bytes`, `to_bits`, `from_bits`, `cast_signed`, `cast_unsigned`, `u32::from`, and `char::from_u32_unchecked`.
- `check_int_to_ptr_transmute` requires an integer source and raw pointer/reference destination, skips literal zero and 1-ZST pointees, computes pointee layout, and emits provenance-oriented diagnostics with suggestions only when the pointee is sized.

## Dependencies

The implementation depends on HIR expression resolution, `LateContext`, `LateLintPass`, `rustc_middle::ty` type inspection, const-context lookup through `TyCtxt`, layout queries for pointees, and span manipulation for multipart suggestions. Diagnostic payloads are defined in `crate::lints`.

## Integration Points

This pass plugs into rustc's late lint traversal via `impl_lint_pass!`. It relies on type checking having populated generic call arguments and expression types. The lint names are public lint declarations consumed by lint registration and diagnostics. `check_unnecessary_transmute` shares policy with standard-library conversion APIs and must track which APIs are stable or const-usable.

## Risks

Suggestion correctness is span-sensitive, especially for explicit generic arguments and nested expressions. Const-context filtering is deliberately narrower than all const evaluation, so broadening it could duplicate hard evaluator errors. Integer-to-pointer detection intentionally skips ZST and null cases to avoid overlap with other lints; changing those exclusions may increase noise. Unsized pointees suppress suggestions because `with_exposed_provenance` cannot directly express them.

## Test/Build Signals

Expected signals are UI lint tests for each transmute category, including const fn/associated const cases, explicit type parameters, signed/unsigned/float/byte conversions, char conversions, bool conversions in and out of const contexts, null integer inputs, ZST pointees, and unsized pointees. Build failures would most likely come from changed `ty` APIs, diagnostic payload fields, or stale diagnostic item names.
