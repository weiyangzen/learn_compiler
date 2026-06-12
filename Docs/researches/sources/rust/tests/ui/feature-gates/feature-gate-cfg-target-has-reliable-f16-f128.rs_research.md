# Research: sources/rust/tests/ui/feature-gates/feature-gate-cfg-target-has-reliable-f16-f128.rs

## Purpose
This UI test verifies that the `cfg_target_has_reliable_f16_f128` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-cfg-target-has-reliable-f16-f128.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-cfg-target-has-reliable-f16-f128.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; cfg and target filtering must stay aligned with supported platforms

## Test and Build Signals
compile flags: --check-cfg=cfg(target_has_reliable_f16,target_has_reliable_f16_math,target_has_reliable_f128,target_has_reliable_f128_math); expected diagnostics are encoded inline (4 diagnostic marker(s))

Notable harness directives: //@ compile-flags: --check-cfg=cfg(target_has_reliable_f16,target_has_reliable_f16_math,target_has_reliable_f128,target_has_reliable_f128_math)

Representative diagnostic markers: //~^ ERROR `cfg(target_has_reliable_f16)` is experimental and subject to change; //~^ ERROR `cfg(target_has_reliable_f16_math)` is experimental and subject to change; //~^ ERROR `cfg(target_has_reliable_f128)` is experimental and subject to change; //~^ ERROR `cfg(target_has_reliable_f128_math)` is experimental and subject to change
