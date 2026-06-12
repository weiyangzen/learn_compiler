# Research: sources/rust/tests/incremental/hashes/struct_constructors.rs

## Purpose
This file is an incremental compilation hash test for struct constructor hashing across fields, values, base update syntax, and tuple/unit constructors. It compiles multiple revisions, changes one targeted construct at a time, and uses `#[rustc_clean]` assertions to check which queries stay reusable and which become dirty.

## Important APIs/Data Structures
- `struct RegularStruct`
- `fn change_field_value_regular_struct`
- `fn change_field_order_regular_struct`
- `fn add_field_regular_struct`
- `fn change_field_label_regular_struct`
- `struct RegularStruct2`
- `fn change_constructor_path_regular_struct`
- `fn function`
- `struct TupleStruct`
- `fn change_field_value_tuple_struct`
- `struct TupleStruct2`
- `fn change_constructor_path_tuple_struct`
- `mod change_constructor_path_indirectly_regular_struct`
- `mod change_constructor_path_indirectly_tuple_struct`

## Control Flow
- `cfg` appears 54 times
- `rustc_clean` appears 36 times
- `for` appears 1 time
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- `use super::RegularStruct as Struct`
- `use super::RegularStruct2 as Struct`
- `use super::TupleStruct as Struct`
- `use super::TupleStruct2 as Struct`
- Standard library use is limited to the constructs needed by the regression, such as traits, macros, futures, intrinsics, allocation, formatting, or collection APIs.

## Integration Points
- Compiletest directives define revisions and build mode: `revisions: bpass1 bpass2 bpass3 bpass4 bpass5 bpass6`; `compile-flags: -Z query-dep-graph -O`; `[bpass1]compile-flags: -Zincremental-ignore-spans`; `[bpass2]compile-flags: -Zincremental-ignore-spans`; `[bpass3]compile-flags: -Zincremental-ignore-spans`; `ignore-backends: gcc`.
- The file integrates with the hash-focused incremental suite and the `-Z query-dep-graph` clean-state checker.

## Risks
- Expected dirty and clean query sets are coupled to rustc query names and invalidation behavior.
- Revision cfg mistakes can change the compared before/after program without obvious syntax failures.
- Span suppression through `-Zincremental-ignore-spans` is intentional; removing it can introduce location-only hash churn.
- Optimized MIR expectations may need adjustment after legitimate MIR optimization changes.

## Test/Build Signals
- directive `revisions: bpass1 bpass2 bpass3 bpass4 bpass5 bpass6`
- directive `compile-flags: -Z query-dep-graph -O`
- directive `[bpass1]compile-flags: -Zincremental-ignore-spans`
- directive `[bpass2]compile-flags: -Zincremental-ignore-spans`
- directive `[bpass3]compile-flags: -Zincremental-ignore-spans`
- directive `ignore-backends: gcc`
- feature gates: `rustc_attrs`
- contains 36 `#[rustc_clean]` assertions

