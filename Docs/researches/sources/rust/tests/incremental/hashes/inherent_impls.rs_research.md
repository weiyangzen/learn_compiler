# Research: sources/rust/tests/incremental/hashes/inherent_impls.rs

## Purpose
This file is an incremental compilation hash test for inherent impl hashing across self type, generics, methods, associated items, and visibility. It compiles multiple revisions, changes one targeted construct at a time, and uses `#[rustc_clean]` assertions to check which queries stay reusable and which become dirty.

## Important APIs/Data Structures
- `struct Foo`
- `fn method_name`
- `fn method_name2`
- `fn method_body`
- `fn method_body_inlined`
- `fn method_privacy`
- `fn method_selfness`
- `fn method_selfmutness`
- `fn add_method_to_impl1`
- `fn add_method_to_impl2`
- `fn add_method_parameter`
- `fn change_method_parameter_name`
- `fn change_method_return_type`
- `fn make_method_inline`
- `fn change_method_parameter_order`
- `fn make_method_unsafe`
- `fn make_method_extern`
- `fn add_lifetime_parameter_to_method`

## Control Flow
- `cfg` appears 252 times
- `rustc_clean` appears 200 times
- `if` appears 8 times
- `for` appears 5 times
- `unsafe` appears 3 times
- named scenarios include `Change Method Name`, `Change Method Body`, `Change Method Body (inlined)`, `Change Method Privacy`, `Change Method Selfness`, `Change Method Selfmutness`, `Add Method To Impl`, `Add Method Parameter`
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- No external crate dependency is declared in this source file.
- Standard library use is limited to the constructs needed by the regression, such as traits, macros, futures, intrinsics, allocation, formatting, or collection APIs.

## Integration Points
- Compiletest directives define revisions and build mode: `edition: 2024`; `revisions: bpass1 bpass2 bpass3 bpass4 bpass5 bpass6`; `compile-flags: -Z query-dep-graph -O`; `[bpass1]compile-flags: -Zincremental-ignore-spans`; `[bpass2]compile-flags: -Zincremental-ignore-spans`; `[bpass3]compile-flags: -Zincremental-ignore-spans`; `ignore-backends: gcc`.
- The file integrates with the hash-focused incremental suite and the `-Z query-dep-graph` clean-state checker.

## Risks
- Expected dirty and clean query sets are coupled to rustc query names and invalidation behavior.
- Revision cfg mistakes can change the compared before/after program without obvious syntax failures.
- Span suppression through `-Zincremental-ignore-spans` is intentional; removing it can introduce location-only hash churn.
- Optimized MIR expectations may need adjustment after legitimate MIR optimization changes.

## Test/Build Signals
- directive `edition: 2024`
- directive `revisions: bpass1 bpass2 bpass3 bpass4 bpass5 bpass6`
- directive `compile-flags: -Z query-dep-graph -O`
- directive `[bpass1]compile-flags: -Zincremental-ignore-spans`
- directive `[bpass2]compile-flags: -Zincremental-ignore-spans`
- directive `[bpass3]compile-flags: -Zincremental-ignore-spans`
- directive `ignore-backends: gcc`
- feature gates: `rustc_attrs`
- contains 200 `#[rustc_clean]` assertions

