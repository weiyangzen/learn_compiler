# Research: sources/rust/tests/ui/feature-gates/feature-gate-io_error_kind_in_core.rs

## Purpose
This UI test verifies that the `io_error_kind_in_core` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: main; statics: _

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
imports std::io::ErrorKind as ErrorKindFromStd, core::io::ErrorKind as ErrorKindFromCore; standard library APIs; core/no_core surface

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-io_error_kind_in_core.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-io_error_kind_in_core.stderr`; edition coverage 2024

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (1 diagnostic marker(s))

Notable harness directives: //@ edition:2024

Representative diagnostic markers: //~^ ERROR use of unstable library feature `core_io`
