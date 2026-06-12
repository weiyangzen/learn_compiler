# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/bitfield-method-same-name.rs

## Purpose
This snapshot verifies name conflict handling when a C++ class has a bitfield and methods with the same logical name.

## Important APIs/data structures
`Foo` stores `_bitfield_1: __BindgenBitfieldUnit<[u8; 1]>`. The bitfield accessor is renamed to `type__bindgen_bitfield` with matching setter and raw variants. Extern C++ methods are emitted as `Foo_type`, `Foo_set_type_`, and `Foo_set_type`, with inherent wrappers `type_`, `set_type_`, and `set_type`.

## Control flow
Bitfield methods read/write a three-bit field at offset 0. Inherent method wrappers directly call the corresponding extern functions.

## Dependencies
The file uses raw C `c_char`, FFI `link_name`, const-generic bitfield helpers, and layout assertions.

## Integration points
It is a golden output for generated identifier disambiguation between fields and methods.

## Risks
Renaming must avoid Rust keyword conflicts and source-name collisions while keeping all APIs reachable. Link-name mistakes would only appear at link time.

## Test/build signals
Assertions enforce `Foo` size/alignment 1. Compilation validates all renamed methods and bitfield accessors coexist.
