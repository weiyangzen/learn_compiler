# Research: sources/rust/tests/codegen-llvm/abi-noundef-cast.rs

## Purpose

`sources/rust/tests/codegen-llvm/abi-noundef-cast.rs` is a LLVM IR codegen compiletest fixture. Verify that `PassMode::Cast` arguments/returns in the Rust ABI carry `noundef` when the original layout provably contains no uninit bytes, and correctly omit it when uninit bytes or padding may be present. See <https://github.com/rust-lang/rust/issues/123183>. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `arg_array_u32x2`, `arg_array_u8x4`, `arg_nested_array`, `arg_array_bool`, `arg_four_u8`, `arg_newtype_wrapper`, `arg_single_variant_enum`, `arg_contains_scalar_pair`, `ret_array_u32x2`, `arg_maybeuninit_u8x8`, `arg_multi_variant_enum`, `arg_struct_field_gap`, `arg_struct_padded_pair_field`, `arg_struct_undef_pair_field`, `arg_triple_maybeuninit_u8`, `arg_struct_trailing_pad`, `arg_tuple_i8_i16`, `arg_tuple_i16_maybeuninit`, and 1 more. Types/data structures: `struct FourU8`, `struct Wrapper`, `struct ContainsScalarPair`, `struct HasFieldGap`, `struct HasPaddedPairField`, `struct HasUndefPairField`, `struct HasTrailingPadding`, `enum SingleVariant`, `enum MultiVariant`. Imports/includes: `std::mem::MaybeUninit`. Crate attributes/features: `crate_type = "lib"`. The file carries 40 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK-SAME`, `CHECK`; notable checked labels/symbols `arg_array_u32x2`, `i64`, `arg_array_u8x4`, `i32`, `arg_nested_array`, `arg_array_bool`, `arg_four_u8`, `arg_newtype_wrapper`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `arg_array_u32x2`, `arg_array_u8x4`, `arg_nested_array`, `arg_array_bool`, `arg_four_u8`, `arg_newtype_wrapper`, `arg_single_variant_enum`, `arg_contains_scalar_pair`, `ret_array_u32x2`, `arg_maybeuninit_u8x8`, `arg_multi_variant_enum`, `arg_struct_field_gap`, `arg_struct_padded_pair_field`, `arg_struct_undef_pair_field`, and 5 more; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `std::mem::MaybeUninit`.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `arg_array_u32x2`, `arg_array_u8x4`, `arg_nested_array`, `arg_array_bool`, `arg_four_u8`, `arg_newtype_wrapper` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; target-specific assumptions must stay aligned with the declared compiletest revisions.

## Test/Build Signals

Compiletest directives include: `compile-flags: -Copt-level=3 -C no-prepopulate-passes`; `only-64bit`. The file carries 40 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK-SAME`, `CHECK`; notable checked labels/symbols `arg_array_u32x2`, `i64`, `arg_array_u8x4`, `i32`, `arg_nested_array`, `arg_array_bool`, `arg_four_u8`, `arg_newtype_wrapper`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
