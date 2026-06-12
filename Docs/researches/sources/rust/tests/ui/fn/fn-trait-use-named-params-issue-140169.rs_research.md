# Research: sources/rust/tests/ui/fn/fn-trait-use-named-params-issue-140169.rs

## Purpose
This UI test targets function signature, function item, function pointer, or call diagnostics in `fn-trait-use-named-params-issue-140169`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
functions: f1, f2, f3, f4, f5, f6, and 1 more

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fn/fn-trait-use-named-params-issue-140169.rs`; paired stderr baseline `sources/rust/tests/ui/fn/fn-trait-use-named-params-issue-140169.stderr`

## Risks
diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (6 diagnostic marker(s))

Representative diagnostic markers: //~ ERROR `Trait(...)` syntax does not support named parameters; //~^ ERROR `Trait(...)` syntax does not support named parameters; //~| ERROR `Trait(...)` syntax does not support named parameters; //~^ ERROR `Trait(...)` syntax does not support c_variadic parameters; //~^ ERROR `Trait(...)` syntax does not support attributes in parameters
