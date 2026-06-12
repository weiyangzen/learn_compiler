# Research: sources/rust/tests/ui/float/classify-runtime-const.rs

## Purpose
This UI test targets floating-point type, conversion, const-eval, or target-capability behavior in `classify-runtime-const`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
functions: black_box, f16, f32, f64, main; macros: assert_test, suite, suite_inner; statics: fn, _; attributes: feature(cfg_target_has_reliable_f16_f128), cfg_attr(target_has_reliable_f16, feature(f16)), cfg(not(ctfe)), cfg(ctfe), allow(unused), cfg(target_has_reliable_f16)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow

## Dependencies
imports std::num::FpCategory::*, std::hint::black_box; standard library APIs

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/float/classify-runtime-const.rs`; revision matrix opt noopt ctfe

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; cfg and target filtering must stay aligned with supported platforms

## Test and Build Signals
run-pass execution is expected after successful compilation; compile flags: -O, -Zmir-opt-level=0, --check-cfg=cfg(target_has_reliable_f16)

Notable harness directives: //@ run-pass; //@ revisions: opt noopt ctfe; //@[opt] compile-flags: -O; //@[noopt] compile-flags: -Zmir-opt-level=0; //@ min-llvm-version: 22; //@ compile-flags: --check-cfg=cfg(target_has_reliable_f16)

Feature attributes under test or enabled for setup: cfg_target_has_reliable_f16_f128
