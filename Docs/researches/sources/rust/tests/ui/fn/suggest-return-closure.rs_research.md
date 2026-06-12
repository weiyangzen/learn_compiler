# Research: sources/rust/tests/ui/fn/suggest-return-closure.rs

## Purpose
This UI test targets function signature, function item, function pointer, or call diagnostics in `suggest-return-closure`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
functions: fn_once, fn_mut, fun, main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fn/suggest-return-closure.rs`; paired stderr baseline `sources/rust/tests/ui/fn/suggest-return-closure.stderr`

## Risks
diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (21 diagnostic marker(s))

Representative diagnostic markers: //~^ ERROR the placeholder `_` is not allowed within types on item signatures for return types [E0121]; //~| NOTE not allowed in type signatures; //~| HELP replace with an appropriate return type; //~| NOTE for more information on `Fn` traits and closure types; //~^ HELP: consider changing this to be mutable; //~| NOTE binding `x` declared here; plus 7 more
