# Research: sources/rust/tests/ui/fn/issue-1451.rs

## Purpose
This UI test targets function signature, function item, function pointer, or call diagnostics in `issue-1451`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
structs: T, S; functions: fooS, fooT, bar, main; attributes: allow(dead_code), allow(non_snake_case), allow(unused_variables)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fn/issue-1451.rs`

## Risks
target ABI or linker differences can affect portability of the scenario

## Test and Build Signals
run-pass execution is expected after successful compilation

Notable harness directives: //@ run-pass
