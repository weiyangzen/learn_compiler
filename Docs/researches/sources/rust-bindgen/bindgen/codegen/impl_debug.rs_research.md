# Research: sources/rust-bindgen/bindgen/codegen/impl_debug.rs

## Purpose
`impl_debug.rs` generates manual `fmt::Debug` implementations for bindgen compound types when automatic deriving is not appropriate or when bindgen needs custom handling for opaque types, unions, bitfields, generics, arrays, vectors, aliases, and function pointers.

## Important APIs/Data Structures
- `gen_debug_impl()` builds the `fmt()` method token stream for one compound item.
- `ImplDebug` is a trait implemented by `FieldData`, `BitfieldUnit`, and `Item` to contribute format-string fragments and interpolation tokens.
- Inputs include `BindgenContext`, compound `Field`s, the owning `Item`, and `CompKind`.
- Uses item/type analysis traits such as `IsOpaque`, `HasTypeParamInArray`, and canonical naming.

## Control Flow
`gen_debug_impl()` starts a format string with the canonical type name. Opaque items print `opaque`, unions print `union`, and structs iterate fields. Data fields delegate to their resolved type item; bitfield units add getter calls for named bitfields. `Item::impl_debug()` skips non-allowlisted items, follows aliases, handles template instantiation opacity, avoids requiring generic type parameters to implement `Debug`, uses reduced output for arrays involving type parameters, formats vectors element-by-element when `std` formatting is available, and prints special placeholders for non-debuggable function pointers.

## Dependencies
- Depends on IR modules for compound metadata, fields, bitfield units, items, and type kinds.
- Depends on `BindgenContext` for naming, allowlist membership, options, and trait path prefixing.
- Uses `proc_macro2`/`quote!` for generated tokens and `std::fmt::Write` for format-string assembly.

## Integration Points
- Called from compound type codegen when bindgen emits a custom `Debug` implementation.
- Bitfield debug output uses generated getter method names, tying this module to field-method naming.
- Honors `use_core` by avoiding `format!` for vector fields when only core formatting is available.
- Interacts with allowlist/blocklist decisions to avoid referencing fields whose types may not implement `Debug`.

## Risks
- Format strings and token lists must remain aligned; mismatches would generate invalid or panicking formatting code.
- Skipping non-allowlisted types avoids compile errors but can reduce debug visibility.
- Alias following can recurse through complex type graphs and relies on canonical type resolution elsewhere.
- Vector formatting differs under `use_core`, so output detail changes by configuration.

## Test/Build Signals
- Expectation tests for derived/manual debug output show generated `fmt()` changes.
- Compiling generated bindings verifies that all referenced fields and getter methods exist and that trait paths are correct.
- no-std/core tests are important for the vector fallback branch.
