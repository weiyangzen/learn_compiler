# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/inline_namespace_conservative.rs

## Purpose
This Rust expectation validates bindgen output for inline functions or namespaces. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `inline_namespace_conservative` test case. 

## Important APIs and Data Structures
- Structs: `Bar`
- Modules: `root`, `foo`, `bar`
- Type aliases: `Ty`
- Public fields: `baz`

## Control Flow
compile-time `const` blocks assert sizes, alignments, and field offsets; modules namespace translated enum constants, inline namespaces, or C++ nested declarations; type aliases preserve source typedefs, enum backing types, function pointer signatures, or opaque handles.

## Dependencies
`std::os::raw` C scalar aliases; `std::mem` layout and initialization helpers; Rust `repr(C)` layout contract.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Downstream compile tests use the embedded layout assertions to detect ABI drift. Generated modules are integration points for namespace and enum-style configuration in bindgen.

## Risks
inline namespace flattening can change public Rust paths and symbol names.

## Test and Build Signals
Contains 27 lines of expected output; has compile-time layout assertions; records derive set `Debug, Default, Copy, Clone`.
