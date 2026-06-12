# Research: sources/rust/tests/ui/feature-gates/feature-gate-import-trait-associated-functions.rs

## Purpose
This UI test verifies that the `import_trait_associated_functions` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: S, B; traits: A, Glob; impls: S, A for B, A for S; functions: new, do_something, f, main; statics: DEFAULT

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
imports std::collections::HashMap, A::{DEFAULT, new}, Default::default, super::A::{self, DEFAULT, new}, Glob::*; standard library APIs

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-import-trait-associated-functions.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-import-trait-associated-functions.stderr`; edition coverage 2018

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (6 diagnostic marker(s))

Notable harness directives: //@ edition:2018

Representative diagnostic markers: //~^ ERROR `use` associated items of traits is unstable [E0658]; //~| ERROR `use` associated items of traits is unstable [E0658]; //~ ERROR `use` associated items of traits is unstable
