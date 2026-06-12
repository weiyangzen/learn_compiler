# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/enum.rs

## Purpose
This Rust expectation validates bindgen output for enum lowering. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `enum` test case. It distinguishes generator behavior for debug-derive suppression.

## Important APIs and Data Structures
- Structs: `foo`
- Type aliases: `foo__bindgen_ty_1`, `Foo`, `Neg`, `NoDebug`, `Debug`
- Constants: `foo_FOO_A`, `foo_FOO_B`, `Foo_Bar`, `Foo_Qux`, `Neg_MinusOne`, `Neg_One`, `NoDebug_NoDebug1`, `NoDebug_NoDebug2`, `Debug_Debug1`, `Debug_Debug2`
- Impl targets: `Default`
- Public fields: `member`

## Control Flow
`Default` implementations zero-initialize generated structs through `MaybeUninit` and `write_bytes`; compile-time `const` blocks assert sizes, alignments, and field offsets; type aliases preserve source typedefs, enum backing types, function pointer signatures, or opaque handles.

## Dependencies
`std::os::raw` C scalar aliases; `std::mem` layout and initialization helpers; `std::ptr` initialization helpers; Rust `repr(C)` layout contract.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Downstream compile tests use the embedded layout assertions to detect ABI drift. Synthetic bindgen names preserve otherwise anonymous or compiler-generated source constructs.

## Risks
enum backing type or constant value changes can silently alter ABI expectations; documentation comments and rustbindgen doc directives must remain attached to the intended items.

## Test and Build Signals
Contains 38 lines of expected output; has compile-time layout assertions; records derive set `Debug, Copy, Clone`.
