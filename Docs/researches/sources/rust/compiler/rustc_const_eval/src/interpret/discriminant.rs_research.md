# Research: sources/rust/compiler/rustc_const_eval/src/interpret/discriminant.rs

## Purpose

This file implements enum and coroutine discriminant handling for the interpreter. It translates between user-visible discriminant values, variant indexes, and the memory tag encoding selected by layout computation. The code supports both direct tag layouts and niche-optimized layouts, and it is also used by the `discriminant_value` intrinsic on enum-like and non-enum values.

## Important APIs/data structures

- `InterpCx::write_discriminant` writes the tag for a requested `VariantIdx` into a destination place, or validates implicit encodings for untagged/single variants.
- `InterpCx::read_discriminant` reads a projectable operand and returns the inhabited `VariantIdx` represented by its layout encoding.
- `InterpCx::discriminant_for_variant` returns the user-visible discriminant as an `ImmTy`, using `Ty::discriminant_for_variant` where the type has explicit discriminants.
- `InterpCx::tag_for_variant` computes the actual memory tag and `FieldIdx` to write, or `None` for implicit encodings.
- Key layout data comes from `rustc_abi::Variants`, `TagEncoding::{Direct,Niche}`, `FieldIdx`, `VariantIdx`, and `TyAndLayout`.
- Values move through `Scalar`, `ScalarInt`, `ImmTy`, and the `Projectable`/`Writeable` abstractions from the interpreter.

## Control flow

Writing starts in `write_discriminant`, which delegates to `tag_for_variant`. Direct encodings convert the variant's discriminant to the tag field's integer size and write it. Niche encodings either return `None` for the untagged variant or compute `niche_start + relative_variant_index` through interpreter arithmetic before writing. For implicit encodings, `write_discriminant` re-reads the place to ensure the current payload actually encodes the requested variant.

Reading starts by deriving the discriminant type layout and inspecting `op.layout().variants`. Empty layouts are immediately UB, inhabited single-variant layouts return their sole index, and multi-variant layouts read the tag field. Direct tags are checked against the tag valid range, cast to the discriminant layout, and matched against ADT or coroutine discriminants. Niche tags are interpreted relative to `niche_start`; values in the niche variant range select an explicit variant, while values outside the range select the untagged variant after valid-range checking. The final variant is rejected if its variant layout is uninhabited.

## Dependencies

- Layout and ABI metadata from `rustc_abi` and `rustc_middle::ty::layout`.
- Type-level discriminant APIs on `Ty`, ADTs, and coroutine args.
- Interpreter projection, reads, writes, scalar conversion, arithmetic, and UB helpers from sibling interpret modules.
- MIR binary arithmetic (`mir::BinOp::{Add,Sub}`) is used for target-correct niche arithmetic rather than host arithmetic.

## Integration points

- `intrinsics.rs` calls `read_discriminant` and `discriminant_for_variant` for `sym::discriminant_value`.
- Downcast/projection logic elsewhere in the interpreter depends on `read_discriminant` returning only valid inhabited variants.
- MIR evaluation and enum assignment use `write_discriminant` to materialize variant changes.
- Layout computation is the contract source: this file assumes `TyAndLayout::for_variant` and `Variants` accurately describe which encodings are representable.

## Risks

- Niche handling is subtle for pointer-valued tags: pointer-to-int conversion can fail during CTFE, so only a narrow non-null niche case is accepted.
- Direct tags can pass a scalar valid range while still not matching any declared variant; this is handled explicitly and must remain so for sparse discriminants.
- Writing an untagged variant without changing payload bytes can silently leave the wrong implicit encoding; the validation read is essential.
- Uninhabited variants are UB on both read and write, which underpins later optimization assumptions.
- Tag-size truncation and sign behavior must stay consistent with ABI layout and target arithmetic.

## Test/build signals

- Relevant tests should cover direct enum discriminants, sparse explicit discriminants, niche-optimized enums such as `Option<NonZero*>` and nullable-pointer options, uninhabited variants, and coroutine discriminants.
- CTFE/Miri tests that exercise `core::intrinsics::discriminant_value` provide integration coverage.
- Debug assertions check tag layout size/sign assumptions and niche variant bounds.
- Build failures would likely surface as type/layout API drift in `rustc_abi`, `TyAndLayout`, or discriminant APIs.
