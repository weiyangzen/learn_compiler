# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-1198-alias-rust-bitfield-enum.rs

## Purpose
This Rust expectation validates bindgen output for enum lowering, field naming and visibility, regression coverage. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `issue-1198-alias-rust-bitfield-enum` test case. 

## Important APIs and Data Structures
- Structs: `MyDupeEnum`, `MyOtherDupeEnum`
- Constants: `A`, `A_alias`, `B`, `C`, `C_alias`, `D`
- Impl targets: `MyDupeEnum`, `MyOtherDupeEnum`

## Control Flow
there is no runtime control flow; the expectation consists of declarations and constants.

## Dependencies
`std::os::raw` C scalar aliases.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. 

## Risks
enum backing type or constant value changes can silently alter ABI expectations; bitfield storage order and accessor offsets are target-sensitive.

## Test and Build Signals
Contains 69 lines of expected output; records derive set `Debug, Copy, Clone, Hash, PartialEq, Eq`.
