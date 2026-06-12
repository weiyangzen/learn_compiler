# Research: sources/rust/src/tools/clippy/build.rs

## Purpose

`build.rs` is Clippy's build script. It forwards Cargo's active profile to the compiled crate and injects version metadata through `rustc_tools_util`.

## Important APIs and Data Structures

The script emits `cargo:rustc-env=PROFILE=...`, `cargo:rerun-if-changed=build.rs`, and invokes `rustc_tools_util::setup_version_info!()`.

## Control Flow

Cargo runs the script before compiling Clippy. The script reads `PROFILE`, emits environment metadata for the main compilation, restricts rebuild triggers to the build script, and expands the version-info setup macro.

## Dependencies

It depends on Cargo build-script directives, the `PROFILE` environment variable, and the `rustc_tools_util` build dependency.

## Integration Points

Clippy binaries can read embedded profile and version information at runtime. CI and release builds rely on this metadata to report accurate tool versions.

## Risks

Missing `PROFILE` would panic, though Cargo normally supplies it. Version metadata correctness depends on `rustc_tools_util` behavior and repository state.

## Test and Build Signals

Signals include successful Cargo build-script execution, correct embedded profile value, and accurate Clippy version output from built binaries.
