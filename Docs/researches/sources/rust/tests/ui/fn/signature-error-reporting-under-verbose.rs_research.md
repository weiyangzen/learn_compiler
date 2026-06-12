# Research: sources/rust/tests/ui/fn/signature-error-reporting-under-verbose.rs

## Purpose
This UI test targets function signature, function item, function pointer, or call diagnostics in `signature-error-reporting-under-verbose`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
functions: foo, needs_ptr, main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fn/signature-error-reporting-under-verbose.rs`; paired stderr baseline `sources/rust/tests/ui/fn/signature-error-reporting-under-verbose.stderr`

## Risks
diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
compile flags: -Zverbose-internals; expected diagnostics are encoded inline (5 diagnostic marker(s))

Notable harness directives: //@ compile-flags: -Zverbose-internals

Representative diagnostic markers: //~^ NOTE function defined here; //~^ ERROR mismatched types; //~| NOTE expected fn pointer, found fn item; //~| NOTE expected fn pointer `fn(i32, u32)`; //~| NOTE arguments to this function are incorrect
