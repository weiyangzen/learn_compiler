# Research: sources/rust/tests/incremental/hashes/trait_defs.rs

## Purpose
This file is an incremental compilation hash test for trait definition hashing across supertraits, associated items, defaults, bounds, and visibility. It compiles multiple revisions, changes one targeted construct at a time, and uses `#[rustc_clean]` assertions to check which queries stay reusable and which become dirty.

## Important APIs/Data Structures
- `trait TraitVisibility`
- `trait TraitUnsafety`
- `trait TraitAddMethod`
- `fn method`
- `trait TraitChangeMethodName`
- `fn methodChanged`
- `trait TraitAddReturnType`
- `trait TraitChangeReturnType`
- `trait TraitAddParameterToMethod`
- `trait TraitChangeMethodParameterName`
- `fn with_default`
- `trait TraitChangeMethodParameterType`
- `trait TraitChangeMethodParameterTypeRef`
- `trait TraitChangeMethodParametersOrder`
- `trait TraitAddMethodAutoImplementation`
- `trait TraitChangeOrderOfMethods`
- `fn method0`
- `fn method1`

## Control Flow
- `cfg` appears 556 times
- `rustc_clean` appears 418 times
- `for` appears 4 times
- `unsafe` appears 3 times
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- `use super::ReferenceType0 as ReturnType`
- `use super::ReferenceType1 as ReturnType`
- `use super::ReferenceType0 as ArgType`
- `use super::ReferenceType1 as ArgType`
- `use super::ReferencedTrait0 as Bound`
- `use super::ReferencedTrait1 as Bound`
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
- feature gates: `rustc_attrs`, `associated_type_defaults`
- contains 418 `#[rustc_clean]` assertions

