# Research: sources/rust/library/compiler-builtins/crates/musl-math-sys/c_patches/alias.c

## Purpose

This C patch supplies wrapper aliases on platforms where the weak alias mechanism used by musl cannot be relied on.

## Important APIs/Data Structures

It declares prefixed alias targets for `lgamma*_r`, `exp10*`, and `remainder*`, then defines wrappers for `lgamma_r`, `lgammaf_r`, `lgammal_r`, `pow10*`, and `drem*` under Apple or MinGW builds.

## Control Flow

When compiled by the build script, the C preprocessor has renamed symbols with `musl_` prefixes. On Apple or MinGW, these concrete wrapper definitions replace weak aliases disabled in `features.h`.

## Dependencies

Dependencies are C compiler support, platform macros `__APPLE__` and `__MINGW32__`, and the rename definitions emitted by `build.rs`.

## Integration Points

The file integrates with `c_patches/features.h` and is always added to the `cc::Build` so alias fallbacks are available when needed.

## Risks

Signature mismatch is the main risk because these wrappers sit at the FFI boundary. The `lgammal_r` declaration uses `long` return while the wrapper returns `long double`, which deserves scrutiny if long-double wrappers are enabled.

## Test/Build Signals

Build signals are successful musl-math-sys compilation on Apple/MinGW-like targets and symbol validation showing only prefixed definitions.
