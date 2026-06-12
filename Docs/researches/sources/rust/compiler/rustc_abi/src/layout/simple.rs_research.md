# Research: sources/rust/compiler/rustc_abi/src/layout/simple.rs

## Purpose
`layout/simple.rs` provides infallible constructors and variant helpers for common `LayoutData` shapes: unit, never, scalar, scalar pair, dummy uninhabited variants, and extracted variant layouts.

## Important APIs/Data Structures
The implemented methods are `LayoutData::unit`, `never_type`, `scalar`, `scalar_pair`, `uninhabited_variant`, and `for_variant`. They build `LayoutData` using `Variants`, `FieldsShape`, `BackendRepr`, `Niche`, `AbiAlign`, `Scalar`, `Size`, and randomization seeds.

## Control Flow
`unit` produces a zero-sized memory layout with arbitrary empty fields. `never_type` produces an uninhabited empty-variant layout. `scalar` derives size, alignment, largest niche, valid range, and a seed from the primitive and range. `scalar_pair` computes the second scalar offset, pair alignment, pair size, and largest niche across both scalar slots. Variant helpers either synthesize a zero-sized uninhabited variant or copy one variant layout out of a multi-variant parent.

## Dependencies
The file depends on `Hash64`, `Idx`, `IndexVec`, `NonZero`, and core ABI types from the crate. It requires `HasDataLayout` for target-specific primitive size and alignment decisions.

## Integration Points
These constructors are used by the broader layout calculator and by any caller needing canonical primitive or synthetic layouts. `for_variant` supports per-variant inspection after enum layout.

## Risks
The constructors encode layout invariants relied on elsewhere. For example, `scalar_pair` must match the pair layout checks in struct and enum layout. Randomization seeds are approximate after type information is erased, so they distinguish remaining ABI-relevant primitive properties but not every source type.

## Test/Build Signals
Signals are indirect through layout tests for primitive values, scalar pairs, enum variants, and never/unit types. Panics in `for_variant` indicate misuse on non-multi-variant parents.
