# Research: sources/rust/tests/ui/fn/fn-arg-count-mismatch-diagnostics.rs

## Purpose
This UI test targets function signature, function item, function pointer, or call diagnostics in `fn-arg-count-mismatch-diagnostics`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
structs: Bar; impls: Bar; functions: foo, bar, function_with_lots_of_arguments, main; macros: delegate_local, delegate_from

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; inline diagnostic comments identify the intended failure points

## Dependencies
aux-build crates delegate_macro.rs; extern crates delegate_macro; imports delegate_macro::delegate

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fn/fn-arg-count-mismatch-diagnostics.rs`; paired stderr baseline `sources/rust/tests/ui/fn/fn-arg-count-mismatch-diagnostics.stderr`

## Risks
diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; target ABI or linker differences can affect portability of the scenario

## Test and Build Signals
auxiliary crates: delegate_macro.rs; expected diagnostics are encoded inline (6 diagnostic marker(s))

Notable harness directives: //@ aux-build: delegate_macro.rs

Representative diagnostic markers: //~^ ERROR function takes 2 arguments but 1; //~^ ERROR function takes 4 arguments but 3; //~^ ERROR function takes 6 arguments but 3; //~^^^^^^^ ERROR this function takes 6 arguments but 5 arguments were supplied [E0061]
