# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/enum_in_template_with_typedef.rs

## Purpose
This Rust expectation validates bindgen output for enum lowering, template handling. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `enum_in_template_with_typedef` test case. 

## Important APIs and Data Structures
- Structs: `std_fbstring_core`
- Enums: `std_fbstring_core_Category`
- Type aliases: `std_fbstring_core_category_type`
- Constants: `Bar`
- Impl targets: `std_fbstring_core_Category`
- Public fields: `_address`

## Control Flow
type aliases preserve source typedefs, enum backing types, function pointer signatures, or opaque handles.

## Dependencies
Rust `repr(C)` layout contract.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. 

## Risks
enum backing type or constant value changes can silently alter ABI expectations; template instantiation names and typedef aliases can collide or be emitted in the wrong namespace.

## Test and Build Signals
Contains 15 lines of expected output; records derive set `Debug, Default, Copy, Clone`, `Debug, Copy, Clone, Hash, PartialEq, Eq`.
