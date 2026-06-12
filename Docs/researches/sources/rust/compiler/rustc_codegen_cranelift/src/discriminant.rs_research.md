# Research: sources/rust/compiler/rustc_codegen_cranelift/src/discriminant.rs

## Purpose

This file handles enum discriminant writes and reads for the Cranelift backend. It translates Rust enum layout metadata from `rustc_abi` into Cranelift IR operations for direct-tag and niche-tag encodings, including explicit handling for 128-bit integer discriminant storage.

## Important APIs/Data Structures

- `codegen_set_discriminant(fx, place, variant_index)`: writes the active variant discriminant into a `CPlace`.
- `codegen_get_discriminant(fx, dest, value, dest_layout)`: computes the Rust-level discriminant for a `CValue` and writes it to `dest`.
- `Variants::{Empty, Single, Multiple}` drives all control flow.
- `TagEncoding::{Direct, Niche}` distinguishes plain tag fields from niche-encoded layouts.
- `CPlace`, `CValue`, `TyAndLayout`, and `VariantIdx` are the local codegen abstractions for storage, values, layouts, and enum variant indices.
- `fx.bcx.ins()` emits Cranelift instructions such as `iconst`, `iconcat`, `isub`, `iadd`, `select`, and integer comparisons.

## Control Flow

`codegen_set_discriminant` first ignores uninhabited target variants. Single-variant layouts require only an assertion. Direct multi-variant layouts locate the tag field, fetch the variant discriminant from `layout.ty`, materialize the integer value with truncation for narrow integer tags or `iconcat` for 128-bit tags, and store it. Niche layouts only write when the selected variant is not the untagged variant; the stored value is `variant_index - niche_variants.start + niche_start`.

`codegen_get_discriminant` returns immediately for uninhabited values. Single-variant layouts synthesize the discriminant directly and store it. For multi-variant layouts it loads the tag field, then either casts a direct tag to the destination integer type or decodes a niche tag. Niche decoding uses either a single equality check for one tagged variant or the general `relative_tag = tag - niche_start` algorithm, then selects between the tagged discriminant and the untagged variant.

## Dependencies

The file depends on `rustc_abi` for enum layout and primitive tag metadata, `rustc_middle::ty` kinds through the prelude, Cranelift integer types and condition codes, and local helpers such as `clif_intcast`, `codegen_icmp_imm`, `CPlace::place_field`, `CValue::by_val`, and scalar load/store methods.

## Integration Points

This module is used by MIR lowering when enum discriminants are assigned or read. It sits between rustc layout computation and Cranelift IR emission, so correctness depends on matching rustc's `Variants` and `TagEncoding` semantics exactly. The output values feed ordinary `CPlace` writes and therefore integrate with the backend's general place/value lowering.

## Risks

- Niche decoding is sensitive to unsigned comparisons, wrapping addition, and the exact `niche_start` offset.
- 128-bit paths manually build values from two `I64` halves; endian or high/low ordering mistakes would affect large discriminants.
- Direct-tag writes truncate according to the tag field size, so an incorrect destination layout would silently encode the wrong value.
- The file deliberately returns for uninhabited layouts and variants; callers must not expect a trap or diagnostic here.

## Test/Build Signals

Useful signals include enum layout and discriminant tests covering single variants, explicit discriminants, narrow integer reprs, niche-optimized enums such as `Option<NonZero*>`, uninhabited variants, and 128-bit reprs. Backend build failures would surface through Cranelift verifier errors if generated value types do not match the expected tag or destination layout.
