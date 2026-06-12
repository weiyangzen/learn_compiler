# Research: sources/rust/library/stdarch/crates/intrinsic-test/src/arm/intrinsic.rs

## Purpose

`arm/intrinsic.rs` defines the ARM-specific intrinsic type wrapper used by the generator.

## Important APIs/Data Structures

The key data structure is `ArmIntrinsicType { data: IntrinsicType, target: String }`, with `Deref` and `DerefMut` implementations to expose the embedded common `IntrinsicType`.

## Control Flow

There is no parsing control flow here; the wrapper stores common type metadata plus the target triple string and lets generic generator code treat it as an `IntrinsicType` through deref coercions.

## Dependencies

Dependencies are `common::intrinsic_helpers::IntrinsicType` and Rust `Deref`/`DerefMut` traits.

## Integration Points

It integrates with `arm/types.rs`, `arm/json_parser.rs`, and the generic `Intrinsic<T>` and `Argument<T>` structures through the `IntrinsicTypeDefinition` trait.

## Risks

Risks are minimal, but target string ownership is duplicated per type and changes to `Deref` behavior would affect generic code assumptions.

## Test/Build Signals

Build signals are successful trait implementations in `arm/types.rs` and generic generator functions accepting `ArmIntrinsicType`.
