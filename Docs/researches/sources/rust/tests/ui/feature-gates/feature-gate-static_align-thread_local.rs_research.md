# Research: sources/rust/tests/ui/feature-gates/feature-gate-static_align-thread_local.rs

## Purpose
This UI test verifies that the `static_align_thread_local` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
statics: THREAD_LOCAL

## Control Flow
the test is declaration-driven; compiler parsing, name resolution, type checking, or feature checking is the main control path; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-static_align-thread_local.rs`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (1 diagnostic marker(s))

Notable harness directives: //@ dont-require-annotations: ERROR; //@ dont-check-compiler-stderr

Representative diagnostic markers: //~^ ERROR the `#[rustc_align_static]` attribute is an experimental feature
