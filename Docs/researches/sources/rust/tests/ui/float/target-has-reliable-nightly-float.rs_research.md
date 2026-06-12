# Research: sources/rust/tests/ui/float/target-has-reliable-nightly-float.rs

## Purpose
This UI test targets floating-point type, conversion, const-eval, or target-capability behavior in `target-has-reliable-nightly-float`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
functions: has_f16, has_f16_math, has_f128, has_f128_math, main; attributes: deny(unexpected_cfgs), feature(cfg_target_has_reliable_f16_f128), cfg(target_has_reliable_f16), cfg(target_has_reliable_f16_math), cfg(target_has_reliable_f128 ), cfg(target_has_reliable_f128_math)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/float/target-has-reliable-nightly-float.rs`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; cfg and target filtering must stay aligned with supported platforms

## Test and Build Signals
run-pass execution is expected after successful compilation; compile flags: --check-cfg=cfg(target_has_reliable_f16,target_has_reliable_f16_math,target_has_reliable_f128,target_has_reliable_f128_math)

Notable harness directives: //@ run-pass; //@ compile-flags: --check-cfg=cfg(target_has_reliable_f16,target_has_reliable_f16_math,target_has_reliable_f128,target_has_reliable_f128_math)

Feature attributes under test or enabled for setup: cfg_target_has_reliable_f16_f128
