# Research: sources/rust/library/std/tests/builtin-clone.rs

## Purpose
This test verifies that built-in `Clone` implementations work for function items, arrays, and large tuples, and that aggregate cloning recursively calls element `clone` implementations.

## Important APIs/Data Structures
`test_clone<T: Clone>` exercises generic clone bounds. The custom struct `S(i32)` implements `Clone` by incrementing its stored value, making it observable whether array and tuple cloning clone each element rather than copying storage blindly.

## Control Flow
The `builtin_clone` test first type-checks cloning for a function item, a 56-element array, and a 17-element tuple. It then clones an array of `S` and a nested tuple of `S`, comparing the results against values with each component incremented by one.

## Dependencies
The file depends on the standard `Clone`, `Debug`, `PartialEq`, and `Eq` traits and the built-in compiler-generated clone implementations for arrays and tuples.

## Integration Points
This is a compiler and library boundary test: library trait semantics rely on compiler support for aggregate built-ins, tuple arity implementations, and array clone lowering.

## Risks
A regression could clone array or tuple memory without invoking element `clone`, miss a tuple arity, or fail to treat function items as cloneable. The custom `S` implementation catches shallow or incorrect element cloning.

## Test/Build Signals
Success requires the test to compile and all `assert_eq!` comparisons to pass. Failures point to either trait availability or incorrect aggregate clone semantics.
