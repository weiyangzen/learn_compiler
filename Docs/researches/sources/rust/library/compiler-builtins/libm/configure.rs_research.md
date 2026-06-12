# Research: sources/rust/library/compiler-builtins/libm/configure.rs

## Purpose

Contains shared build-script configuration logic for libm, libm-test, compiler-builtins, and related test crates. It normalizes Cargo environment values and emits cfg flags used throughout the codebase.

## Important APIs/Data Structures

`Config` stores library kind, manifest/out directories, optimization level, Cargo features, target triple components, target arch/env/families/os/vendor/features, and reliable f16/f128 flags. `Library` selects which crate profile is being configured. `emit` computes and emits cfgs. `set_cfg` prints check-cfg and optional rustc-cfg lines. `env_flag` parses boolean-like environment variables.

## Control Flow

`Config::from_env` reads `LIBM_BUILD_VERBOSE`, target metadata, features, and reliability flags from environment variables. `emit` derives helper booleans such as unstable-float, intrinsics-enabled, optimized build, thumb/thumb1, x86 without SSE2, and no-panic mode. It then matches on `Library` to emit the correct set of cfgs and, for `LibmTest`, environment values used in test logs.

## Dependencies

The file depends only on `std` build-script APIs. It is included by build scripts such as `libm/build.rs`; other crate build scripts in the broader workspace use the same shared logic by selecting different `Library` variants.

## Integration Points

The generated cfgs drive feature gates in `libm/src/lib.rs`, precision rules in tests, extensive-test iteration policy, architecture-specific math implementations, and public internal exposure. It is the central policy point for when f16/f128 support is considered reliable.

## Risks

This code assumes Cargo provides required environment variables and panics if they are absent. The reliability checks depend on compiler-provided cfgs for f16/f128; stale assumptions can either disable supported tests or enable code that the backend cannot handle.

## Test/Build Signals

Build signals are `cargo:rustc-check-cfg`, `cargo:rustc-cfg`, `cargo:rustc-env`, and verbose `cargo:warning` lines. Test logs in `libm-test` expose selected features, opt level, and target features emitted from this configuration.
