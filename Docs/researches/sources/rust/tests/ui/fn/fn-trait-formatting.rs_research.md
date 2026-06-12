# Research: sources/rust/tests/ui/fn/fn-trait-formatting.rs

## Purpose
This UI test targets function signature, function item, function pointer, or call diagnostics in `fn-trait-formatting`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
functions: needs_fn, main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fn/fn-trait-formatting.rs`; paired stderr baseline `sources/rust/tests/ui/fn/fn-trait-formatting.stderr`

## Risks
diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (10 diagnostic marker(s))

Notable harness directives: //@ dont-require-annotations: NOTE

Representative diagnostic markers: //~^ ERROR mismatched types; //~| NOTE expected unit type `()`; //~| NOTE found struct `Box<dyn FnOnce(isize)>`; //~| NOTE found struct `Box<dyn Fn(isize, isize)>`; //~| NOTE found struct `Box<dyn FnMut() -> isize>`; //~^ ERROR expected a `Fn(isize)` closure, found `{integer}`
