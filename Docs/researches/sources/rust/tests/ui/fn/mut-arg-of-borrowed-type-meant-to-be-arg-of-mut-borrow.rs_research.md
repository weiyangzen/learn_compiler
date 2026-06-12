# Research: sources/rust/tests/ui/fn/mut-arg-of-borrowed-type-meant-to-be-arg-of-mut-borrow.rs

## Purpose
This UI test targets function signature, function item, function pointer, or call diagnostics in `mut-arg-of-borrowed-type-meant-to-be-arg-of-mut-borrow`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
structs: Object; functions: change_object, change_object2, change_object3, main; attributes: deny(unused_assignments), allow(unused_mut)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fn/mut-arg-of-borrowed-type-meant-to-be-arg-of-mut-borrow.rs`; paired stderr baseline `sources/rust/tests/ui/fn/mut-arg-of-borrowed-type-meant-to-be-arg-of-mut-borrow.stderr`; rustfix baseline `sources/rust/tests/ui/fn/mut-arg-of-borrowed-type-meant-to-be-arg-of-mut-borrow.fixed`

## Risks
diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (9 diagnostic marker(s))

Notable harness directives: //@ run-rustfix

Representative diagnostic markers: //~ HELP you might have meant to mutate; //~ ERROR mismatched types; //~^ HELP you might have meant to mutate; //~^ ERROR `object2` does not live long enough; //~| ERROR value assigned to `object` is never read; //~ HELP consider changing this to be mutable; plus 1 more
