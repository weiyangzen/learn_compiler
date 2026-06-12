# Research: sources/rust/library/alloctests/tests/const_fns.rs

## Purpose
Checks that selected allocation-related and collection APIs can be used in constant contexts, especially empty `Vec`, `String`, `BTreeMap`, and `BTreeSet` construction and length queries.

## Important APIs/Data Structures
Uses const values and `std::collections::{BTreeMap, BTreeSet}`. The test exercises const constructors and methods enabled by root features such as `const_heap` and `const_btree_len`.

## Control Flow
The file defines constants using allocation-facing APIs that are const-capable, then `test_const` asserts their runtime-visible lengths or values. Compilation itself is part of the test because invalid const use would fail before execution.

## Dependencies
Depends on `std::collections` and const feature gates declared in the test root.

## Integration Points
Protects the const-evaluation surface of alloc types. It links language/library feature availability to observable tests in `alloctests`.

## Risks
Const APIs are unstable and can change names or permitted operations. Runtime assertions are simple; most failures appear as compile errors.

## Test/Build Signals
Build success proves the const expressions are accepted. `test_const` assertions verify the constants produce expected runtime values.
