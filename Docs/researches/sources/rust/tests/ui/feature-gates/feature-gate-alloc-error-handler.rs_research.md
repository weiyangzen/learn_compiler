# Research: sources/rust/tests/ui/feature-gates/feature-gate-alloc-error-handler.rs

## Purpose
This UI test verifies that the `alloc_error_handler` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: oom, panic; attributes: no_std

## Control Flow
top-level functions provide isolated compile-time fixtures rather than a complex runtime path; inline diagnostic comments identify the intended failure points

## Dependencies
imports core::alloc::Layout; core/no_core surface

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-alloc-error-handler.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-alloc-error-handler.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
compile flags: -C panic=abort; expected diagnostics are encoded inline (1 diagnostic marker(s))

Notable harness directives: //@ compile-flags:-C panic=abort

Representative diagnostic markers: //~ ERROR use of unstable library feature `alloc_error_handler`
