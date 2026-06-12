# Research: sources/rust/tests/ui/feature-gates/feature-gate-public_private_dependencies.rs

## Purpose
This UI test verifies that the `public_private_dependencies` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: Foo; functions: main; attributes: deny(exported_private_dependencies)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion

## Dependencies
aux-build crates pub_dep.rs; extern crates pub_dep

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-public_private_dependencies.rs`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; target ABI or linker differences can affect portability of the scenario

## Test and Build Signals
run-pass execution is expected after successful compilation; auxiliary crates: pub_dep.rs

Notable harness directives: //@ run-pass; //@ aux-build:pub_dep.rs
