# Research: sources/rust/tests/incremental/hashes/type_defs.rs

## Purpose
This file is an incremental compilation hash test for type alias hashing across alias name, target type, generics, visibility, and bounds. It compiles multiple revisions, changes one targeted construct at a time, and uses `#[rustc_clean]` assertions to check which queries stay reusable and which become dirty.

## Important APIs/Data Structures
- `type ChangePrimitiveType`
- `type ChangeMutability`
- `type ChangeLifetime`
- `struct Struct1`
- `struct Struct2`
- `type ChangeTypeStruct`
- `type ChangeTypeTuple`
- `enum Enum1`
- `enum Enum2`
- `type ChangeTypeEnum`
- `type AddTupleField`
- `type ChangeNestedTupleField`
- `type AddTypeParam`
- `type AddTypeParamBound`
- `type AddTypeParamBoundWhereClause`
- `type AddLifetimeParam`
- `type AddLifetimeParamBound`
- `type AddLifetimeParamBoundWhereClause`

## Control Flow
- `cfg` appears 64 times
- `rustc_clean` appears 32 times
- `for` appears 3 times
- named scenarios include `Change type (primitive)`, `Change mutability`, `Change type (struct)`, `Change type (tuple)`, `Change type (enum)`, `Add tuple field`, `Change nested tuple field`, `Add type param`
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- `use super::ReferencedTrait1 as Trait`
- `use super::ReferencedTrait2 as Trait`
- Standard library use is limited to the constructs needed by the regression, such as traits, macros, futures, intrinsics, allocation, formatting, or collection APIs.

## Integration Points
- Compiletest directives define revisions and build mode: `revisions: bpass1 bpass2 bpass3`; `compile-flags: -Z query-dep-graph -O`; `ignore-backends: gcc`.
- The file integrates with the hash-focused incremental suite and the `-Z query-dep-graph` clean-state checker.

## Risks
- Expected dirty and clean query sets are coupled to rustc query names and invalidation behavior.
- Revision cfg mistakes can change the compared before/after program without obvious syntax failures.
- Span suppression through `-Zincremental-ignore-spans` is intentional; removing it can introduce location-only hash churn.
- Optimized MIR expectations may need adjustment after legitimate MIR optimization changes.

## Test/Build Signals
- directive `revisions: bpass1 bpass2 bpass3`
- directive `compile-flags: -Z query-dep-graph -O`
- directive `ignore-backends: gcc`
- feature gates: `rustc_attrs`
- contains 32 `#[rustc_clean]` assertions

