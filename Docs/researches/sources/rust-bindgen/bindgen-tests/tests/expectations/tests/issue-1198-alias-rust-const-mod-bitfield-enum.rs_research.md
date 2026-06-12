# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-1198-alias-rust-const-mod-bitfield-enum.rs

## Purpose
This Rust expectation validates bindgen output for enum lowering, field naming and visibility, regression coverage. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `issue-1198-alias-rust-const-mod-bitfield-enum` test case. 

## Important APIs and Data Structures
- Modules: `MyDupeEnum`, `MyOtherDupeEnum`
- Type aliases: `Type`
- Constants: `A`, `A_alias`, `B`, `C`, `C_alias`, `D`

## Control Flow
modules namespace translated enum constants, inline namespaces, or C++ nested declarations; type aliases preserve source typedefs, enum backing types, function pointer signatures, or opaque handles.

## Dependencies
`std::os::raw` C scalar aliases.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Generated modules are integration points for namespace and enum-style configuration in bindgen.

## Risks
enum backing type or constant value changes can silently alter ABI expectations; bitfield storage order and accessor offsets are target-sensitive.

## Test and Build Signals
Contains 17 lines of expected output.
