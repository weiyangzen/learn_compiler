# Research: sources/rust/library/stdarch/crates/intrinsic-test/src/x86/types.rs

## Purpose

`x86/types.rs` parses, normalizes, and renders x86 XML parameter types for generated intrinsic tests.

## Important APIs/Data Structures

It implements `IntrinsicTypeDefinition for X86IntrinsicType`, including `c_type`, `rust_type`, `get_load_function`, and `rust_scalar_type`, and defines `X86IntrinsicType::from_param`, `from_c`, and `update_simd_len`.

## Control Flow

`from_param` starts from raw C type strings, applies `etype`, memory/immediate widths, mask handling, void-pointer defaults, unsigned correction, immediate const marking, and known XML fixes for `__m512h` entries. Rendering then emits C typedef names, Rust primitive/vector names, scalar array types, and load helper names.

## Dependencies

Dependencies are common type helpers, x86 XML `Parameter`, `TypeKind`, `Sign`, `itertools`, and helper functions declared in `x86/config.rs`.

## Integration Points

This file is the bridge between Intel XML metadata and the generic generator; `xml_parser.rs` uses it for every return and parameter type.

## Risks

Risks include many raw-string heuristics, `todo!`/`unreachable!` paths for unknown types, signedness corrections that may disagree with Rust API names, and load-helper naming drift.

## Test/Build Signals

Build/test signals are generated x86 crates compiling for parsed scalar, mask, and vector types and resolving all generated load expressions.
