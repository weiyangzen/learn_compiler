# Research: sources/rust/tests/incremental/hashes/trait_impls.rs

## Purpose
This file is an incremental compilation hash test for trait impl hashing across target trait, self type, associated items, generics, and where clauses. It compiles multiple revisions, changes one targeted construct at a time, and uses `#[rustc_clean]` assertions to check which queries stay reusable and which become dirty.

## Important APIs/Data Structures
- `struct Foo`
- `trait ChangeMethodNameTrait`
- `fn method_name`
- `fn method_name2`
- `trait ChangeMethodBodyTrait`
- `trait ChangeMethodBodyTraitInlined`
- `trait ChangeMethodSelfnessTrait`
- `trait RemoveMethodSelfnessTrait`
- `trait ChangeMethodSelfmutnessTrait`
- `trait ChangeItemKindTrait`
- `fn name`
- `type name`
- `trait RemoveItemTrait`
- `type TypeName`
- `trait AddItemTrait`
- `trait ChangeHasValueTrait`
- `trait AddDefaultTrait`
- `trait AddArgumentTrait`

## Control Flow
- `cfg` appears 206 times
- `rustc_clean` appears 148 times
- `for` appears 39 times
- `unsafe` appears 1 time
- `panic` appears 1 time
- named scenarios include `Change Method Name`, `Change Method Body`, `Change Method Body (inlined fn)`, `Change Method Selfness`, `Change Method Selfmutness`, `Change item kind`, `Remove item`, `Add item`
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- No external crate dependency is declared in this source file.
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
- feature gates: `rustc_attrs`, `specialization`
- contains 148 `#[rustc_clean]` assertions

