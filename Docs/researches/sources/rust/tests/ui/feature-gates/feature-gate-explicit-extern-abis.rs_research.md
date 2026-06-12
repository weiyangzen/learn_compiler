# Research: sources/rust/tests/ui/feature-gates/feature-gate-explicit-extern-abis.rs

## Purpose
This UI test verifies that the `explicit_extern_abis` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: _foo, _bar, main; attributes: cfg_attr(future_feature, feature(explicit_extern_abis))

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; unsafe blocks/items appear where the language feature requires them

## Dependencies
foreign ABI blocks C/default

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-explicit-extern-abis.rs`; revision matrix current current_feature future future_feature

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; target ABI or linker differences can affect portability of the scenario; unsafe constructs are intentional test inputs and should not be simplified away

## Test and Build Signals
check-pass compile success is expected; compile flags: -Z unstable-options

Notable harness directives: //@ revisions: current current_feature future future_feature; //@ [current] run-rustfix; //@ [current] check-pass; //@ [current_feature] run-rustfix; //@ [current_feature] check-pass; //@ [future] edition: future; //@ [future] compile-flags: -Z unstable-options; //@ [future] run-rustfix; plus 3 more
