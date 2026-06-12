# Research: sources/rust/tests/ui/fn/fn-item-type.rs

## Purpose
This UI test targets function signature, function item, function pointer, or call diagnostics in `fn-item-type`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
traits: Foo; impls: Foo for T; functions: foo, bar, eq, main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fn/fn-item-type.rs`; paired stderr baseline `sources/rust/tests/ui/fn/fn-item-type.stderr`

## Risks
diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (17 diagnostic marker(s))

Notable harness directives: //@ dont-require-annotations: NOTE

Representative diagnostic markers: //~^ ERROR mismatched types; //~| NOTE expected fn item `fn(_) -> _ {foo::<u8>}`; //~| NOTE found fn item `fn(_) -> _ {bar::<u8>}`; //~| NOTE expected fn item, found a different fn item; //~| NOTE different fn items have unique types, even if their signatures are the same; //~| NOTE expected `u8`, found `i8`; plus 5 more
