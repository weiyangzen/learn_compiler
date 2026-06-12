# Research: sources/rust/compiler/rustc_public/src/abi.rs

## Purpose
This module defines stable/public representations of target ABI and type layout information: function ABIs, argument passing modes, memory layout shape, value ABI categories, scalar primitives, calling conventions, and representation options.

## Important APIs/data structures
Core types include `FnAbi`, `ArgAbi`, `PassMode`, `TyAndLayout`, `Layout`, `LayoutShape`, `FieldsShape`, `VariantsShape`, `VariantFields`, `TagEncoding`, `ValueAbi`, `Scalar`, `Primitive`, `IntegerLength`, `FloatLength`, `AddressSpace`, `WrappingRange`, `CallConvention`, `ReprFlags`, `IntegerType`, and `ReprOptions`. `Layout::shape` queries the compiler interface. Helper methods compute sizedness, field ordering by offset, field counts, primitive sizes, valid-range behavior, and bit widths.

## Control flow
Most types are passive serialized data. Query-backed flow enters through `Layout::shape`, which calls `with(|cx| cx.layout_shape(self))`. Local methods derive facts from stored data: `FieldsShape::fields_by_offset_order` sorts field indices by offsets, `ValueAbi::is_unsized` treats unsized aggregates specially, and `WrappingRange::is_full` validates against a machine-size max before checking wraparound coverage.

## Dependencies
The module depends on `serde`, `rustc_public` compiler TLS (`with`), MIR field indices, target machine info and size wrappers, type identifiers (`Ty`, `VariantIdx`, `Align`), thread-local index wrappers, and the crate `Error` type.

## Integration points
`Instance::fn_abi`, `CompilerInterface::instance_abi`, function pointer ABI queries, type layout queries, and allocation/lowering code use these types to move ABI facts out of rustc internals. Serialization makes them suitable for tools consuming stable MIR.

## Risks
ABI shapes must track rustc and LLVM/backend calling convention changes. `Opaque` fields hide internal ABI attributes, limiting precise downstream interpretation. `WrappingRange::is_full` errors on sizes over 128 bits, so future wider scalar models would need changes.

## Test/build signals
Build failures in `Stable` conversions or bridge implementations indicate internal ABI drift. Targeted tests should cover field ordering, zero-sized/unsized layout helpers, valid range wraparound, primitive sizing for pointer and fixed-size scalars, and serialization of layout IDs.
