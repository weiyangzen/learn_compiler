# Research: sources/rust/tests/ui/fn/fn-pointer-mismatch.rs

## Purpose
This UI test targets function signature, function item, function pointer, or call diagnostics in `fn-pointer-mismatch`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
functions: foo, bar, foobar, main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; pattern matching participates in the checked behavior; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fn/fn-pointer-mismatch.rs`; paired stderr baseline `sources/rust/tests/ui/fn/fn-pointer-mismatch.stderr`

## Risks
diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (17 diagnostic marker(s))

Notable harness directives: //@ dont-require-annotations: NOTE

Representative diagnostic markers: //~^ ERROR `if` and `else` have incompatible types; //~| NOTE different fn items have unique types, even if their signatures are the same; //~^ ERROR mismatched types; //~| NOTE expected fn item `fn(_) -> _ {foo}`; //~| NOTE found fn item `fn(_) -> _ {bar}`; //~| NOTE expected fn pointer `fn(_) -> _`; plus 3 more
