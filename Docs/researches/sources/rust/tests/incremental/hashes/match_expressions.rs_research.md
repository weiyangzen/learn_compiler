# Research: sources/rust/tests/incremental/hashes/match_expressions.rs

## Purpose
This file is an incremental compilation hash test for match expression hashing across scrutinees, arms, patterns, guards, and ordering. It compiles multiple revisions, changes one targeted construct at a time, and uses `#[rustc_clean]` assertions to check which queries stay reusable and which become dirty.

## Important APIs/Data Structures
- `fn add_arm`
- `fn change_order_of_arms`
- `fn add_guard_clause`
- `fn change_guard_clause`
- `fn add_at_binding`
- `fn change_name_of_at_binding`
- `fn change_simple_name_to_pattern`
- `fn change_name_in_pattern`
- `fn change_mutability_of_binding_in_pattern`
- `fn add_ref_to_binding_in_pattern`
- `fn add_amp_to_binding_in_pattern`
- `fn change_rhs_of_arm`
- `fn add_alternative_to_arm`
- scenario labels: `Add Arm`, `Change Order Of Arms`, `Add Guard Clause`, `Change Guard Clause`, `Change Simple Binding To Pattern`, `Change Name In Pattern`, `Change Mutability Of Binding In Pattern`, `Add `ref` To Binding In Pattern`

## Control Flow
- `cfg` appears 78 times
- `rustc_clean` appears 52 times
- `if` appears 3 times
- `match` appears 27 times
- `for` appears 1 time
- named scenarios include `Add Arm`, `Change Order Of Arms`, `Add Guard Clause`, `Change Guard Clause`, `Change Simple Binding To Pattern`, `Change Name In Pattern`, `Change Mutability Of Binding In Pattern`, `Add `ref` To Binding In Pattern`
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
- feature gates: `rustc_attrs`
- contains 52 `#[rustc_clean]` assertions

