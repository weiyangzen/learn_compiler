# Research: sources/rust/tests/incremental/hashes/for_loops.rs

## Purpose
This file is an incremental compilation hash test for for-loop hashing across iterables, patterns, labels, break/continue, and body changes. It compiles multiple revisions, changes one targeted construct at a time, and uses `#[rustc_clean]` assertions to check which queries stay reusable and which become dirty.

## Important APIs/Data Structures
- `fn change_loop_body`
- `fn change_iteration_variable_name`
- `fn change_iteration_variable_pattern`
- `fn change_iterable`
- `fn add_break`
- `fn add_loop_label`
- `fn add_loop_label_to_break`
- `fn change_break_label`
- `fn add_loop_label_to_continue`
- `fn change_continue_label`
- `fn change_continue_to_break`
- scenario labels: `Change loop body`, `Change iteration variable name`, `Change iteration variable pattern`, `Change iterable`, `Add break`, `Add loop label`, `Add loop label to break`, `Change break label`

## Control Flow
- `cfg` appears 66 times
- `rustc_clean` appears 44 times
- `loop` appears 4 times
- `for` appears 28 times
- named scenarios include `Change loop body`, `Change iteration variable name`, `Change iteration variable pattern`, `Change iterable`, `Add break`, `Add loop label`, `Add loop label to break`, `Change break label`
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
- contains 44 `#[rustc_clean]` assertions

