# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/enum-default-rust.rs

## Purpose
This Rust expectation validates bindgen output for enum lowering. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `enum-default-rust` test case. It distinguishes generator behavior for debug-derive suppression.

## Important APIs and Data Structures
- Structs: `foo`
- Enums: `foo__bindgen_ty_1`, `Foo`, `NoDebug`, `Debug`
- Modules: `Neg`
- Type aliases: `Type`
- Constants: `foo_FOO_A`, `foo_FOO_B`, `MinusOne`, `One`
- Impl targets: `Default`
- Public fields: `member`

## Control Flow
`Default` implementations zero-initialize generated structs through `MaybeUninit` and `write_bytes`; compile-time `const` blocks assert sizes, alignments, and field offsets; modules namespace translated enum constants, inline namespaces, or C++ nested declarations; type aliases preserve source typedefs, enum backing types, function pointer signatures, or opaque handles.

## Dependencies
`std::os::raw` C scalar aliases; `std::mem` layout and initialization helpers; `std::ptr` initialization helpers; Rust `repr(C)` layout contract.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Downstream compile tests use the embedded layout assertions to detect ABI drift. Generated modules are integration points for namespace and enum-style configuration in bindgen. Synthetic bindgen names preserve otherwise anonymous or compiler-generated source constructs.

## Risks
enum backing type or constant value changes can silently alter ABI expectations; documentation comments and rustbindgen doc directives must remain attached to the intended items.

## Test and Build Signals
Contains 56 lines of expected output; has compile-time layout assertions; records derive set `Debug, Copy, Clone`, `Debug, Copy, Clone, Hash, PartialEq, Eq`, `Copy, Clone, Hash, PartialEq, Eq`.
