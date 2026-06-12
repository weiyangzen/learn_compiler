# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/enum_explicit_type.rs

## Purpose
This Rust expectation validates bindgen output for enum lowering. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `enum_explicit_type` test case. 

## Important APIs and Data Structures
- Enums: `Foo`, `Neg`, `Bigger`, `MuchLong`, `MuchLongLong`, `MuchULongLong`, `BoolEnumsAreFun`, `BoolEnumsAreFun2`, `_bindgen_ty_1`
- Type aliases: `MyType`
- Constants: `AnonymousVariantOne`, `AnonymousVariantTwo`

## Control Flow
type aliases preserve source typedefs, enum backing types, function pointer signatures, or opaque handles.

## Dependencies
only the Rust core language items emitted in the file.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Synthetic bindgen names preserve otherwise anonymous or compiler-generated source constructs.

## Risks
enum backing type or constant value changes can silently alter ABI expectations.

## Test and Build Signals
Contains 53 lines of expected output; records derive set `Debug, Copy, Clone, Hash, PartialEq, Eq`.
