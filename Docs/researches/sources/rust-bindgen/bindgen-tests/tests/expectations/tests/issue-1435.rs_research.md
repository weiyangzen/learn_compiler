# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-1435.rs

## Purpose
This Rust expectation validates bindgen output for regression coverage. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `issue-1435` test case. 

## Important APIs and Data Structures
- Modules: `root`, `ns`
- Type aliases: `AB`
- Constants: `AB_A`, `AB_B`

## Control Flow
extern blocks expose imported C ABI symbols without Rust-side bodies; modules namespace translated enum constants, inline namespaces, or C++ nested declarations; type aliases preserve source typedefs, enum backing types, function pointer signatures, or opaque handles.

## Dependencies
`std::os::raw` C scalar aliases; symbol remapping through `#[link_name]`.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Generated modules are integration points for namespace and enum-style configuration in bindgen. Extern declarations connect Rust callers to C or C++ symbols with the recorded ABI spelling.

## Risks
ABI strings, safety requirements, or Rust-version-specific extern syntax can break compilation.

## Test and Build Signals
Contains 18 lines of expected output; must parse and type-check extern ABI declarations.
