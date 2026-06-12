# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/enum_explicit_type_constants.rs

## Purpose
This Rust expectation validates bindgen output for enum lowering. It is not hand-written library logic; it is a golden file that records the exact Rust items, attributes, ABI declarations, and layout checks expected for the `enum_explicit_type_constants` test case. 

## Important APIs and Data Structures
- Type aliases: `Foo`, `Neg`, `Bigger`, `MuchLong`, `MuchLongLong`, `MuchULongLong`, `BoolEnumsAreFun`, `MyType`, `BoolEnumsAreFun2`, `_bindgen_ty_1`
- Constants: `Foo_Bar`, `Foo_Qux`, `Neg_MinusOne`, `Neg_One`, `Bigger_Much`, `Bigger_Larger`, `MuchLong_MuchLow`, `MuchLongLong_I64_MIN`, `MuchULongLong_MuchHigh`, `BoolEnumsAreFun_Value`, `BoolEnumsAreFun2_Value2`, `AnonymousVariantOne`, `AnonymousVariantTwo`

## Control Flow
type aliases preserve source typedefs, enum backing types, function pointer signatures, or opaque handles.

## Dependencies
`std::os::raw` C scalar aliases.

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. Synthetic bindgen names preserve otherwise anonymous or compiler-generated source constructs.

## Risks
enum backing type or constant value changes can silently alter ABI expectations.

## Test and Build Signals
Contains 25 lines of expected output.
