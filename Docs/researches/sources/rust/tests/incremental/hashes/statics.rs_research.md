# Research: sources/rust/tests/incremental/hashes/statics.rs

## Purpose
This file is an incremental compilation hash test for static item hashing across mutability, type, initializer, attributes, and visibility. It compiles multiple revisions, changes one targeted construct at a time, and uses `#[rustc_clean]` assertions to check which queries stay reusable and which become dirty.

## Important APIs/Data Structures
- `static STATIC_VISIBILITY`
- `static STATIC_MUTABILITY`
- `static mut`
- `static STATIC_LINKAGE`
- `static STATIC_NO_MANGLE`
- `static STATIC_THREAD_LOCAL`
- `static STATIC_CHANGE_TYPE_1`
- `static STATIC_CHANGE_TYPE_2`
- `static STATIC_CHANGE_VALUE_1`
- `static STATIC_CHANGE_VALUE_2`
- `static STATIC_CHANGE_VALUE_3`
- `static STATIC_CHANGE_VALUE_4`
- `struct ReferencedType1`
- `struct ReferencedType2`
- `static STATIC_CHANGE_TYPE_INDIRECTLY_1`
- `static STATIC_CHANGE_TYPE_INDIRECTLY_2`
- `mod static_change_type_indirectly`

## Control Flow
- `cfg` appears 76 times
- `rustc_clean` appears 52 times
- `for` appears 1 time
- `unsafe` appears 1 time
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- `use super::ReferencedType1 as Type`
- `use super::ReferencedType2 as Type`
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
- feature gates: `rustc_attrs`, `linkage`, `thread_local`
- contains 52 `#[rustc_clean]` assertions

