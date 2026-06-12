# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/func_return_must_use.rs

## Purpose
This Rust expectation validates bindgen output for function signatures. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `func_return_must_use` test case. 

## Important APIs and Data Structures
- Structs: `MustUseStruct`, `AnnotatedStruct`, `PlainStruct`
- Type aliases: `MustUseInt`, `AnnotatedInt`, `TypedefPlainStruct`
- Public functions/methods: `return_int`, `return_struct`, `return_annotated_int`, `return_plain_int`, `return_annotated_struct`, `return_plain_struct`, `return_typedef_struct`
- Public fields: `a`

## Control Flow
extern blocks expose imported C ABI symbols without Rust-side bodies; compile-time `const` blocks assert sizes, alignments, and field offsets; type aliases preserve source typedefs, enum backing types, function pointer signatures, or opaque handles.

## Dependencies
`std::os::raw` C scalar aliases; `std::mem` layout and initialization helpers; Rust `repr(C)` layout contract; Rust `#[must_use]` diagnostics.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Downstream compile tests use the embedded layout assertions to detect ABI drift. Extern declarations connect Rust callers to C or C++ symbols with the recorded ABI spelling. Synthetic bindgen names preserve otherwise anonymous or compiler-generated source constructs.

## Risks
documentation comments and rustbindgen doc directives must remain attached to the intended items; ABI strings, safety requirements, or Rust-version-specific extern syntax can break compilation.

## Test and Build Signals
Contains 72 lines of expected output; has compile-time layout assertions; records derive set `Debug, Default, Copy, Clone`; must parse and type-check extern ABI declarations.
