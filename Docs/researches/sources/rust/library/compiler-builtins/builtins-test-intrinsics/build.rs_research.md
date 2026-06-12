# Research: sources/rust/library/compiler-builtins/builtins-test-intrinsics/build.rs

## Purpose

This build script emits target configuration flags for the `builtins-test-intrinsics` crate. It lets the test source conditionally compile f16/f128 and platform-specific intrinsic coverage based on the target environment.

## Important APIs/Data Structures

The script includes `../libm/configure.rs` as module `configure` and uses `Config::from_env(Library::BuiltinsTestIntrinsics)` plus `configure::emit`.

## Control Flow

At build time, `main` tells Cargo to rerun if `../libm/configure.rs` changes, creates a configuration from environment variables for the `BuiltinsTestIntrinsics` library role, and emits cfg flags through the shared configure logic.

## Dependencies

It depends on the relative libm configure module and Cargo build-script environment variables such as target architecture, OS, vendor, env, and feature information.

## Integration Points

The cfgs emitted here are consumed by `src/main.rs` to decide whether f16 and f128 intrinsic cases should compile. The script keeps this crate aligned with libm/compiler-builtins target capability detection.

## Risks

If the shared configure API changes, this script can fail to compile. Incorrect cfg emission could either skip important intrinsic symbols or compile unsupported f16/f128 operations for a target.

## Test/Build Signals

Build success indicates the shared configure module is compatible. The meaningful signal is that target-specific cfgs allow `builtins-test-intrinsics` to compile and link only the intrinsics expected for that target.
