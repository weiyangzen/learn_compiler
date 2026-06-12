# Research: sources/rust/tests/ui/float/conv-bits-runtime-const.rs

## Purpose
This UI test targets floating-point type, conversion, const-eval, or target-capability behavior in `conv-bits-runtime-const`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
functions: has_broken_floats, f16, f32, f64, f128, main; macros: both_assert; statics: _, QUIET_NAN, SIGNALING_NAN; attributes: feature(cfg_target_has_reliable_f16_f128), cfg_attr(target_has_reliable_f16, feature(f16)), cfg_attr(target_has_reliable_f128, feature(f128)), allow(unused_macro_rules), cfg(target_has_reliable_f16), cfg(target_has_reliable_f128)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow

## Dependencies
imports std::hint::black_box; standard library APIs

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/float/conv-bits-runtime-const.rs`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; cfg and target filtering must stay aligned with supported platforms

## Test and Build Signals
run-pass execution is expected after successful compilation; compile flags: -Zmir-opt-level=0

Notable harness directives: //@ compile-flags: -Zmir-opt-level=0; //@ run-pass

Feature attributes under test or enabled for setup: cfg_target_has_reliable_f16_f128
