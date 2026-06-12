# Research: sources/rust/tests/ui/feature-gates/feature-gate-unqualified-local-imports.rs

## Purpose
This UI test verifies that the `unqualified_local_imports` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: main; attributes: allow(unqualified_local_imports)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-unqualified-local-imports.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-unqualified-local-imports.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
check-pass compile success is expected; expected diagnostics are encoded inline (1 diagnostic marker(s))

Notable harness directives: //@ check-pass

Representative diagnostic markers: //~^ WARNING unknown lint: `unqualified_local_imports`
