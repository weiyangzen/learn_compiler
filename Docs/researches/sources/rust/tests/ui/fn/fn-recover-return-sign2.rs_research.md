# Research: sources/rust/tests/ui/fn/fn-recover-return-sign2.rs

## Purpose
This UI test targets function signature, function item, function pointer, or call diagnostics in `fn-recover-return-sign2`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
functions: foo

## Control Flow
top-level functions provide isolated compile-time fixtures rather than a complex runtime path; macro expansion is part of the exercised flow; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fn/fn-recover-return-sign2.rs`; paired stderr baseline `sources/rust/tests/ui/fn/fn-recover-return-sign2.stderr`

## Risks
diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (2 diagnostic marker(s))

Representative diagnostic markers: //~^ ERROR return types are denoted using `->`; //~| ERROR expected one of `+`, `->`, `::`, `where`, or `{`, found `=>`
