# Research: sources/rust/tests/ui/float/f32-into-f32.rs

## Purpose
This UI test targets floating-point type, conversion, const-eval, or target-capability behavior in `f32-into-f32`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
functions: foo, main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/float/f32-into-f32.rs`; revision matrix old-solver next-solver

## Risks
diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
run-pass execution is expected after successful compilation; compile flags: -Znext-solver; expected diagnostics are encoded inline (8 diagnostic marker(s))

Notable harness directives: //@ revisions: old-solver next-solver; //@[next-solver] compile-flags: -Znext-solver; //@ run-pass; //@ run-rustfix

Representative diagnostic markers: //~^ WARN falling back to `f32`; //~| WARN this was previously accepted
