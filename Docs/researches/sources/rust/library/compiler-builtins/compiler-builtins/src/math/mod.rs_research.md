# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/math/mod.rs

## Purpose
Bridges compiler-builtins math symbols to the vendored `libm` math implementation and defines availability groups for full and partial math APIs.

## Important APIs/Data Structures
Includes `libm_math` from `../../../libm/src/math/mod.rs`. The `libm_intrinsics!` macro wraps libm functions as `extern "C"` intrinsics. Modules `full_availability` and `partial_availability` expose different sets of functions based on target and feature cfgs, including `lgamma_r` and `lgammaf_r` wrappers with sign outputs.

## Control Flow
Generated functions forward arguments directly to matching `libm_math` functions. Availability is controlled at compile time by cfgs for Windows, Apple, `f16_enabled`, `f128_enabled`, and other target restrictions.

## Dependencies
Depends on the vendored libm source tree, the `intrinsics!` macro, floating type feature gates, and target cfgs.

## Integration Points
Provides C math runtime symbols from compiler-builtins when the target lacks or expects bundled libm-style functions.

## Risks
The relative path to libm is a build-time coupling. Function availability must match platform expectations to avoid duplicate symbols or missing libcalls. `lgamma*_r` must write sign outputs correctly.

## Test/Build Signals
Build should compile with and without extended float features. Math tests should compare forwarded functions to libm expectations and verify symbol sets on Windows, Apple, and non-Apple Unix targets.
