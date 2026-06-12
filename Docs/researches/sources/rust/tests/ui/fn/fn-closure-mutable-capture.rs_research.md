# Research: sources/rust/tests/ui/fn/fn-closure-mutable-capture.rs

## Purpose
This UI test targets function signature, function item, function pointer, or call diagnostics in `fn-closure-mutable-capture`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
functions: bar, foo, main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fn/fn-closure-mutable-capture.rs`; paired stderr baseline `sources/rust/tests/ui/fn/fn-closure-mutable-capture.stderr`

## Risks
diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (5 diagnostic marker(s))

Representative diagnostic markers: //~ NOTE change this to accept `FnMut` instead of `Fn`; //~^ ERROR cannot assign to `x`, as it is a captured variable in a `Fn` closure; //~| NOTE cannot assign; //~| NOTE expects `Fn` instead of `FnMut`; //~| NOTE in this closure
