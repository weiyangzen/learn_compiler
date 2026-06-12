# Research: sources/rust/tests/incremental/hashes/extern_mods.rs

## Purpose
This file is an incremental compilation hash test for foreign module hashing, including ABI, link names, signatures, and visibility. It compiles multiple revisions, changes one targeted construct at a time, and uses `#[rustc_clean]` assertions to check which queries stay reusable and which become dirty.

## Important APIs/Data Structures
- `fn change_function_name1`
- `fn change_function_name2`
- `fn change_parameter_name`
- `fn change_parameter_type`
- `fn change_return_type`
- `fn add_parameter`
- `fn add_return_type`
- `fn make_function_variadic`
- `fn change_calling_convention`
- `fn make_function_public`
- `fn add_function1`
- `fn add_function2`
- `fn change_link_name`
- `type c_i32`
- `type c_i64`
- `fn indirectly_change_parameter_type`
- `fn indirectly_change_return_type`
- `mod indirectly_change_parameter_type`

## Control Flow
- `cfg` appears 78 times
- `rustc_clean` appears 52 times
- `for` appears 1 time
- named scenarios include `Change function name`, `Change parameter name`, `Change parameter type`, `Change return type`, `Add parameter`, `Add return type`, `Make function variadic`, `Change calling convention`
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- `use super::c_i32 as c_int`
- `use super::c_i64 as c_int`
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
- feature gates: `rustc_attrs`, `unboxed_closures`
- contains 52 `#[rustc_clean]` assertions

