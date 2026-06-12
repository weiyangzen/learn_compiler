# Research: sources/rust/tests/ui/fn/fn-recover-return-sign.rs

## Purpose
This UI test targets function signature, function item, function pointer, or call diagnostics in `fn-recover-return-sign`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
functions: a, b, bar, baz, foo, main; attributes: allow(unused)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; pattern matching participates in the checked behavior; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fn/fn-recover-return-sign.rs`; paired stderr baseline `sources/rust/tests/ui/fn/fn-recover-return-sign.stderr`; rustfix baseline `sources/rust/tests/ui/fn/fn-recover-return-sign.fixed`

## Risks
diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (4 diagnostic marker(s))

Notable harness directives: //@ run-rustfix

Representative diagnostic markers: //~^ ERROR return types are denoted using `->`
