# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-1488-enum-new-type.rs

## Purpose
This Rust expectation validates bindgen output for enum lowering, regression coverage. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `issue-1488-enum-new-type` test case. 

## Important APIs and Data Structures
- Structs: `FooAlias`, `BarAlias`, `QuxAlias`, `BazAlias`
- Enums: `Qux`
- Modules: `Bar`
- Type aliases: `Foo`, `Type`, `Baz`
- Constants: `Foo_A`, `Foo_B`, `C`, `D`, `Baz_G`, `Baz_H`
- Public fields: `Bar`

## Control Flow
modules namespace translated enum constants, inline namespaces, or C++ nested declarations; type aliases preserve source typedefs, enum backing types, function pointer signatures, or opaque handles.

## Dependencies
`std::os::raw` C scalar aliases.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Generated modules are integration points for namespace and enum-style configuration in bindgen.

## Risks
enum backing type or constant value changes can silently alter ABI expectations.

## Test and Build Signals
Contains 45 lines of expected output; records derive set `Debug, Copy, Clone`, `Debug, Copy, Clone, Hash, PartialEq, Eq`.
