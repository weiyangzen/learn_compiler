# Research: sources/rust/tests/ui/feature-gates/feature-gate-native_link_modifiers_as_needed.rs

## Purpose
This UI test verifies that the `native_link_modifiers_as_needed` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: main; attributes: cfg(in_attr), link(name = "foo", kind = "dylib", modifiers = "+as-needed")

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion

## Dependencies
foreign ABI blocks C

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-native_link_modifiers_as_needed.rs`; revision matrix in_attr in_flag

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; target ABI or linker differences can affect portability of the scenario; cfg and target filtering must stay aligned with supported platforms

## Test and Build Signals
compile flags: -l dylib:+as-needed=foo

Notable harness directives: //@ revisions: in_attr in_flag; //@[in_flag] compile-flags: -l dylib:+as-needed=foo
