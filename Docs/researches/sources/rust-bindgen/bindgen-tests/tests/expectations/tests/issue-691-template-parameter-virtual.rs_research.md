# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-691-template-parameter-virtual.rs

## Purpose
checks template parameter handling for types with virtual-method/vtable placeholders.

## Important APIs/Data Structures
`VirtualMethods__bindgen_vtable`, `VirtualMethods`, `Set`, and `ServoElementSnapshotTable`.

## Control Flow
defaults zero-initialize placeholder structs; no virtual dispatch is implemented in Rust.

## Dependencies
depends on raw vtable pointer representation and standard zeroing default.

## Integration Points
integrates C++ virtual class layout placeholders with template-derived container fields.

## Risks
risk is vtable pointer layout drift, invalid zero defaults, or unresolved template parameters.

## Test/Build Signals
layout assertions for vtable-backed structs and table fields provide signals.
