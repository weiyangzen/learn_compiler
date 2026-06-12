# Research: sources/rust/tests/ui/float/f16-into-f32.rs

## Purpose
This UI test targets floating-point type, conversion, const-eval, or target-capability behavior in `f16-into-f32`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
functions: convert, main; attributes: feature(f16, f32_from_f16), allow(unused)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/float/f16-into-f32.rs`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate

## Test and Build Signals
build-pass compilation is expected

Notable harness directives: //@ build-pass

Feature attributes under test or enabled for setup: f16, f32_from_f16
