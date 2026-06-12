# Research: sources/rust/tests/ui/feature-gates/doc-rust-logo.rs

## Purpose
This UI test covers feature-gate enforcement and unstable-language diagnostics for `doc-rust-logo`, usually by compiling a focused crate that should either pass under selected flags or emit stable gate diagnostics.

## Important APIs and Data Structures
functions: main; attributes: doc(rust_logo)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/doc-rust-logo.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/doc-rust-logo.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (1 diagnostic marker(s))

Representative diagnostic markers: //~^ ERROR the `#[doc(rust_logo)]` attribute is used for Rust branding
