# Research: sources/rust/tests/incremental/hashes/panic_exprs.rs

## Purpose
This file is an incremental compilation hash test for panic expression hashing across payloads and formatting inputs. It compiles multiple revisions, changes one targeted construct at a time, and uses `#[rustc_clean]` assertions to check which queries stay reusable and which become dirty.

## Important APIs/Data Structures
- `fn indexing`
- `fn arithmetic_overflow_plus`
- `fn arithmetic_overflow_minus`
- `fn arithmetic_overflow_mult`
- `fn arithmetic_overflow_negation`
- `fn division_by_zero`
- `fn mod_by_zero`
- `fn shift_left`
- `fn shift_right`

## Control Flow
- `cfg` appears 36 times
- `rustc_clean` appears 18 times
- `for` appears 1 time
- `panic` appears 1 time
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- No external crate dependency is declared in this source file.
- Standard library use is limited to the constructs needed by the regression, such as traits, macros, futures, intrinsics, allocation, formatting, or collection APIs.

## Integration Points
- Compiletest directives define revisions and build mode: `revisions: bpass1 bpass2 bpass3`; `compile-flags: -Z query-dep-graph -C debug-assertions -O`; `ignore-backends: gcc`.
- The file integrates with the hash-focused incremental suite and the `-Z query-dep-graph` clean-state checker.

## Risks
- Expected dirty and clean query sets are coupled to rustc query names and invalidation behavior.
- Revision cfg mistakes can change the compared before/after program without obvious syntax failures.
- Span suppression through `-Zincremental-ignore-spans` is intentional; removing it can introduce location-only hash churn.
- Optimized MIR expectations may need adjustment after legitimate MIR optimization changes.

## Test/Build Signals
- directive `revisions: bpass1 bpass2 bpass3`
- directive `compile-flags: -Z query-dep-graph -C debug-assertions -O`
- directive `ignore-backends: gcc`
- feature gates: `rustc_attrs`
- contains 18 `#[rustc_clean]` assertions

