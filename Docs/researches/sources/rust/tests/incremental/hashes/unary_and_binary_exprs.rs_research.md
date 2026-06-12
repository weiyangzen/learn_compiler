# Research: sources/rust/tests/incremental/hashes/unary_and_binary_exprs.rs

## Purpose
This file is an incremental compilation hash test for unary and binary expression hashing across operators, operands, assignments, comparisons, casts, and borrows. It compiles multiple revisions, changes one targeted construct at a time, and uses `#[rustc_clean]` assertions to check which queries stay reusable and which become dirty.

## Important APIs/Data Structures
- `fn const_negation`
- `fn const_bitwise_not`
- `fn var_negation`
- `fn var_bitwise_not`
- `fn var_deref`
- `fn first_const_add`
- `fn second_const_add`
- `fn first_var_add`
- `fn second_var_add`
- `fn plus_to_minus`
- `fn plus_to_mult`
- `fn plus_to_div`
- `fn plus_to_mod`
- `fn and_to_or`
- `fn bitwise_and_to_bitwise_or`
- `fn bitwise_and_to_bitwise_xor`
- `fn bitwise_and_to_lshift`
- `fn bitwise_and_to_rshift`

## Control Flow
- `cfg` appears 168 times
- `rustc_clean` appears 112 times
- `for` appears 1 time
- named scenarios include `Change constant operand of negation`, `Change constant operand of bitwise not`, `Change variable operand of negation`, `Change variable operand of bitwise not`, `Change variable operand of deref`, `Change first constant operand of addition`, `Change second constant operand of addition`, `Change first variable operand of addition`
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
- contains 112 `#[rustc_clean]` assertions

