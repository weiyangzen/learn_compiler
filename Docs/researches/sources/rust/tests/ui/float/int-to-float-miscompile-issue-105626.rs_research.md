# Research: sources/rust/tests/ui/float/int-to-float-miscompile-issue-105626.rs

## Purpose
This UI test targets floating-point type, conversion, const-eval, or target-capability behavior in `int-to-float-miscompile-issue-105626`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
functions: main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow

## Dependencies
imports std::hint::black_box; standard library APIs

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/float/int-to-float-miscompile-issue-105626.rs`

## Risks
cfg and target filtering must stay aligned with supported platforms

## Test and Build Signals
run-pass execution is expected after successful compilation; compile flags: -Ctarget-feature=+sse2; target/test filters: //@ only-x86

Notable harness directives: //@ run-pass; //@ only-x86; //@ compile-flags: -Ctarget-feature=+sse2
