# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/enum-doc-mod.rs

## Purpose
This Rust expectation validates bindgen output for enum lowering. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `enum-doc-mod` test case. 

## Important APIs and Data Structures
- Modules: `B`
- Type aliases: `Type`
- Constants: `VAR_A`, `VAR_B`, `VAR_C`, `VAR_D`, `VAR_E`, `VAR_F`

## Control Flow
modules namespace translated enum constants, inline namespaces, or C++ nested declarations; type aliases preserve source typedefs, enum backing types, function pointer signatures, or opaque handles.

## Dependencies
`std::os::raw` C scalar aliases.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Generated modules are integration points for namespace and enum-style configuration in bindgen.

## Risks
enum backing type or constant value changes can silently alter ABI expectations; documentation comments and rustbindgen doc directives must remain attached to the intended items.

## Test and Build Signals
Contains 22 lines of expected output.
