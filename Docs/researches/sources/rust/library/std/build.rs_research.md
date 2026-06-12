# Research: sources/rust/library/std/build.rs

## Purpose
This build script emits target-specific cfgs and environment values for the standard library build.

## Important APIs/Data Structures
`main` reads `CARGO_CFG_TARGET_ARCH`, `CARGO_CFG_TARGET_OS`, `CARGO_CFG_TARGET_VENDOR`, and `CARGO_CFG_TARGET_ENV`. It emits check-cfg declarations for `netbsd10`, `no_global_oom_handling`, `restricted_std`, `backtrace_in_libstd`, and `vxworks_lt_25_09`. `vxworks_version_code` parses `WIND_RELEASE_ID`.

## Control Flow
The script always reruns if `build.rs` changes. It enables `netbsd10` when requested by `RUSTC_STD_NETBSD10`. It emits `restricted_std` for targets not in the explicit supported list unless a synthetic bootstrap target is present. It always enables `backtrace_in_libstd` and sets `STD_ENV_ARCH`. For VxWorks, it emits `vxworks_lt_25_09` when the parsed version is below 25.09.

## Dependencies
It depends only on `std::env` and Cargo build-script output conventions.

## Integration Points
The emitted cfgs gate code throughout `std`, especially platform support, backtrace integration, allocation docs, and restricted standard-library builds for no-std-like targets.

## Risks
The long supported-target allowlist can drift when new targets are added. Mis-parsed environment variables can incorrectly enable restricted std or VxWorks compatibility cfgs. Cargo output uses both `cargo:` and `cargo::` forms, so consistency matters for older Cargo compatibility.

## Test/Build Signals
Build logs show emitted cfgs and environment values. Cross-target std builds are the main validation; unexpected-cfg linting catches use of undeclared cfg names.
