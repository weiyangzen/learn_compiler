# Research: sources/rust/tests/incremental/hashes/struct_defs.rs

## Purpose
This file is an incremental compilation hash test for struct definition hashing across field layout, visibility, generics, reprs, and where clauses. It compiles multiple revisions, changes one targeted construct at a time, and uses `#[rustc_clean]` assertions to check which queries stay reusable and which become dirty.

## Important APIs/Data Structures
- `struct LayoutPacked`
- `struct LayoutC`
- `struct TupleStructFieldType`
- `struct TupleStructAddField`
- `struct TupleStructFieldVisibility`
- `struct RecordStructFieldType`
- `struct RecordStructFieldName`
- `struct RecordStructAddField`
- `struct RecordStructFieldVisibility`
- `struct AddLifetimeParameter`
- `struct AddLifetimeParameterBound`
- `struct AddLifetimeParameterBoundWhereClause`
- `struct AddTypeParameter`
- `struct AddTypeParameterBound`
- `struct AddTypeParameterBoundWhereClause`
- `struct EmptyStruct`
- `struct Visibility`
- `struct ReferencedType1`

## Control Flow
- `cfg` appears 125 times
- `rustc_clean` appears 84 times
- `for` appears 3 times
- named scenarios include `Layout`, `Tuple Struct Change Field Type`, `Tuple Struct Add Field`, `Tuple Struct Field Visibility`, `Record Struct Field Type`, `Record Struct Field Name`, `Record Struct Add Field`, `Record Struct Field Visibility`
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- `use super::ReferencedType1 as FieldType`
- `use super::ReferencedType2 as FieldType`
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
- feature gates: `rustc_attrs`
- contains 84 `#[rustc_clean]` assertions

