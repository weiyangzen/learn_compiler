# Research: sources/rust/tests/incremental/hashes/function_interfaces.rs

## Purpose
This file is an incremental compilation hash test for function interface hashing across names, ABI, unsafety, generics, parameters, returns, and bounds. It compiles multiple revisions, changes one targeted construct at a time, and uses `#[rustc_clean]` assertions to check which queries stay reusable and which become dirty.

## Important APIs/Data Structures
- `fn add_parameter`
- `fn add_return_type`
- `fn type_of_parameter`
- `fn type_of_parameter_ref`
- `fn order_of_parameters`
- `fn make_unsafe`
- `fn make_extern`
- `fn type_parameter`
- `fn lifetime_parameter`
- `fn trait_bound`
- `fn builtin_bound`
- `fn lifetime_bound`
- `fn second_trait_bound`
- `fn second_builtin_bound`
- `fn second_lifetime_bound`
- `fn inline`
- `fn inline_never`
- `fn no_mangle`

## Control Flow
- `cfg` appears 146 times
- `rustc_clean` appears 96 times
- `for` appears 1 time
- `unsafe` appears 2 times
- named scenarios include `Add Parameter`, `Add Return Type`, `Change Parameter Type`, `Change Parameter Type Reference`, `Change Parameter Order`, `Unsafe`, `Extern`, `Type Parameter`
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- `use super::ReferencedType1 as ReturnType`
- `use super::ReferencedType2 as ReturnType`
- `use super::ReferencedType1 as ParameterType`
- `use super::ReferencedType2 as ParameterType`
- `use super::ReferencedTrait1 as Trait`
- `use super::ReferencedTrait2 as Trait`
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
- feature gates: `linkage`, `rustc_attrs`
- contains 96 `#[rustc_clean]` assertions

