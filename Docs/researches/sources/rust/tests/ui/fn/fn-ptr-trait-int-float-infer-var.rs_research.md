# Research: sources/rust/tests/ui/fn/fn-ptr-trait-int-float-infer-var.rs

## Purpose
This UI test targets function signature, function item, function pointer, or call diagnostics in `fn-ptr-trait-int-float-infer-var`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
traits: MyCmp; impls: MyCmp for f32; functions: cmp, main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fn/fn-ptr-trait-int-float-infer-var.rs`

## Risks
main risk is accidental broadening or weakening of the regression assertion during edits

## Test and Build Signals
check-pass compile success is expected

Notable harness directives: //@ check-pass
