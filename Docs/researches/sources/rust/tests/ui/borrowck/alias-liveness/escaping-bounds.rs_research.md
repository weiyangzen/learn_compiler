# Research: sources/rust/tests/ui/borrowck/alias-liveness/escaping-bounds.rs

## Purpose

`sources/rust/tests/ui/borrowck/alias-liveness/escaping-bounds.rs` is a compile-pass regression for borrow-check liveness for aliases, opaque types, and higher-ranked lifetimes, centered on escaping bounds. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `foo`, `test`, `main`.
- structs: `MentionsLifetimeAndType`.
- traits: `Foo`.
- type aliases: `Assoc`.

## Control flow

The test is organized around entry through `main`. Representative calls or macros include `type`, `a`, `MentionsLifetimeAndType`, `main`. Successful compilation or the emitted diagnostics provide the result.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.

## Risks

borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

compiletest directives: `check-pass`.
