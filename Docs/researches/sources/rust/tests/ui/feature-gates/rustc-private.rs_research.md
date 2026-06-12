# Research: sources/rust/tests/ui/feature-gates/rustc-private.rs

## Purpose
This UI test covers feature-gate enforcement and unstable-language diagnostics for `rustc-private`, usually by compiling a focused crate that should either pass under selected flags or emit stable gate diagnostics.

## Important APIs and Data Structures
functions: main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
extern crates cfg_if

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/rustc-private.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/rustc-private.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; target ABI or linker differences can affect portability of the scenario

## Test and Build Signals
expected diagnostics are encoded inline (1 diagnostic marker(s))

Notable harness directives: // gate-test-rustc_private

Representative diagnostic markers: //~ ERROR  use of unstable library feature `rustc_private`
