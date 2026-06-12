# Research: sources/rust/tests/ui/fn/fn_def_coercion.rs

## Purpose
This UI test targets function signature, function item, function pointer, or call diagnostics in `fn_def_coercion`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
functions: foo, f, g, h, i, j, and 2 more

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; pattern matching participates in the checked behavior; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fn/fn_def_coercion.rs`; paired stderr baseline `sources/rust/tests/ui/fn/fn_def_coercion.stderr`

## Risks
diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (9 diagnostic marker(s))

Representative diagnostic markers: //~ ERROR: lifetime may not live long enough; //~ ERROR lifetime may not live long enough
