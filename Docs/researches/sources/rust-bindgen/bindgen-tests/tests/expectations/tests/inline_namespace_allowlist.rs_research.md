# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/inline_namespace_allowlist.rs

## Purpose
This Rust expectation validates bindgen output for inline functions or namespaces. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `inline_namespace_allowlist` test case. 

## Important APIs and Data Structures
- Modules: `root`, `std`
- Type aliases: `string`

## Control Flow
modules namespace translated enum constants, inline namespaces, or C++ nested declarations; type aliases preserve source typedefs, enum backing types, function pointer signatures, or opaque handles.

## Dependencies
`std::os::raw` C scalar aliases.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Generated modules are integration points for namespace and enum-style configuration in bindgen.

## Risks
inline namespace flattening can change public Rust paths and symbol names.

## Test and Build Signals
Contains 11 lines of expected output.
