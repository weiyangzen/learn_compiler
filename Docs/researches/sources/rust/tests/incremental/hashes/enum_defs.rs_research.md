# Research: sources/rust/tests/incremental/hashes/enum_defs.rs

## Purpose
This file is an incremental compilation hash test for enum definition hashing across variants, discriminants, generics, visibility, reprs, and where clauses. It compiles multiple revisions, changes one targeted construct at a time, and uses `#[rustc_clean]` assertions to check which queries stay reusable and which become dirty.

## Important APIs/Data Structures
- `enum EnumVisibility`
- `enum EnumChangeNameCStyleVariant`
- `enum EnumChangeNameTupleStyleVariant`
- `enum EnumChangeNameStructStyleVariant`
- `enum EnumChangeValueCStyleVariant0`
- `enum EnumChangeValueCStyleVariant1`
- `enum EnumAddCStyleVariant`
- `enum EnumRemoveCStyleVariant`
- `enum EnumAddTupleStyleVariant`
- `enum EnumRemoveTupleStyleVariant`
- `enum EnumAddStructStyleVariant`
- `enum EnumRemoveStructStyleVariant`
- `enum EnumChangeFieldTypeTupleStyleVariant`
- `enum EnumChangeFieldTypeStructStyleVariant`
- `enum EnumChangeFieldNameStructStyleVariant`
- `enum EnumChangeOrderTupleStyleVariant`
- `enum EnumChangeFieldOrderStructStyleVariant`
- `enum EnumAddFieldTupleStyleVariant`

## Control Flow
- `cfg` appears 222 times
- `rustc_clean` appears 148 times
- `for` appears 3 times
- named scenarios include `Change enum visibility`, `Change name of a c-style variant`, `Change name of a tuple-style variant`, `Change name of a struct-style variant`, `Change the value of a c-style variant`, `Add a c-style variant`, `Remove a c-style variant`, `Add a tuple-style variant`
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
- feature gates: `rustc_attrs`, `stmt_expr_attributes`
- contains 148 `#[rustc_clean]` assertions

