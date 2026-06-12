# Research: sources/rust/library/stdarch/crates/intrinsic-test/src/x86/intrinsic.rs

## Purpose

`x86/intrinsic.rs` defines the x86-specific intrinsic type wrapper used by the generator.

## Important APIs/Data Structures

The key data structure is `X86IntrinsicType { data: IntrinsicType, param: Parameter }`, with `Deref` and `DerefMut` implementations to expose common type metadata.

## Control Flow

The wrapper stores both normalized type information and the original XML parameter metadata, enabling generic code to use common fields while x86 rendering can still inspect `type_data`, `etype`, memory width, and immediate metadata.

## Dependencies

Dependencies are `common::intrinsic_helpers::IntrinsicType`, `x86::xml_parser::Parameter`, and Rust deref traits.

## Integration Points

It integrates with `x86/types.rs`, `x86/xml_parser.rs`, and generic `Argument`/`Intrinsic` generation.

## Risks

Risks are low, but keeping original XML metadata means downstream logic can depend on raw string quirks as well as normalized fields.

## Test/Build Signals

Build signals are successful `IntrinsicTypeDefinition` implementation and x86 parser output accepted by common generators.
