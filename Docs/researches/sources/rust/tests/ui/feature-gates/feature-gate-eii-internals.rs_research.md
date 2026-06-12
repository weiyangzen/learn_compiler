# Research: sources/rust/tests/ui/feature-gates/feature-gate-eii-internals.rs

## Purpose
This UI test verifies that the `decl_macro` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
attributes: feature(decl_macro), feature(rustc_attrs)

## Control Flow
the test is declaration-driven; compiler parsing, name resolution, type checking, or feature checking is the main control path; unsafe blocks/items appear where the language feature requires them; inline diagnostic comments identify the intended failure points

## Dependencies
foreign ABI blocks Rust

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-eii-internals.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-eii-internals.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; target ABI or linker differences can affect portability of the scenario; unsafe constructs are intentional test inputs and should not be simplified away

## Test and Build Signals
expected diagnostics are encoded inline (2 diagnostic marker(s))

Feature attributes under test or enabled for setup: decl_macro, rustc_attrs

Representative diagnostic markers: //~ ERROR use of unstable library feature `eii_internals`; //~ ERROR: cannot find a built-in macro with name `foo`
