# Research: sources/rust/library/compiler-builtins/crates/util/build.rs

## Purpose

This build script imports the shared libm configuration logic and emits cfgs for the util crate.

## Important APIs/Data Structures

It includes `../../libm/configure.rs` as module `configure`, then uses `Config::from_env(Library::Util)` and `configure::emit`.

## Control Flow

Cargo runs the script, watches the shared configure file, creates a util-specific config from environment and features, and emits cfg settings such as unstable float availability.

## Dependencies

Dependencies are the shared configure file and Cargo environment variables.

## Integration Points

It integrates util with the same configuration decisions used by libm and libm-test, keeping `f16_enabled` and `f128_enabled` handling consistent.

## Risks

The relative include path is fragile if the directory layout changes. Configuration drift can make util compile different operation sets than libm-test.

## Test/Build Signals

Build signal is successful util compilation with expected cfgs and rerun behavior when `libm/configure.rs` changes.
