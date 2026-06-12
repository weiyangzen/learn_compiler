# Research: sources/rust/library/std/src/sys/cmath.rs

## Purpose
Declares C/libm math entry points used by floating-point implementations in `std` on non-test builds.

## Important APIs/Data Structures
An extern block declares safe functions such as `acos`, `asin`, `atan2`, hyperbolic functions, `hypot`, `log1p`, gamma/error functions, and f128 variants. It also declares or implements f32 variants, with special shims for 32-bit x86 MSVC. AIX provides an `lgammaf_r` shim via `lgamma_r`.

## Control Flow
Most targets link directly to libm or compiler-builtins symbols. On `windows-msvc-x86`, missing f32 functions promote inputs to f64, compute, and cast back to f32. On AIX, `lgammaf_r` is synthesized from the f64 routine.

## Dependencies
Depends on target libm/compiler-builtins symbols and cfg-specific link names for MSVC `_hypot`/`_hypotf`.

## Integration Points
Used by standard floating-point method implementations that need platform math functions not provided directly by core.

## Risks
Extern symbol availability varies by target and C runtime. Promotion shims are approximate. f128 symbols require target/toolchain support.

## Test/Build Signals
`#![cfg(not(test))]` avoids unit-test linking. Build/link failures are the main signal for missing math symbols on a target.
