# Research: sources/rust/src/bootstrap/build.rs

## Purpose
This build script passes Cargo's host triple into the bootstrap crate as a compile-time environment variable.

## Important APIs/Data Structures
The only function is `main()`. It reads `HOST` from the build-script environment and prints Cargo directives: `cargo:rerun-if-changed=build.rs` and `cargo:rustc-env=BUILD_TRIPLE={host}`.

## Control Flow
At build-script execution time, the script reads `HOST`, emits rerun metadata, and injects `BUILD_TRIPLE` for bootstrap code.

## Dependencies
It depends on `std::env` and Cargo build-script conventions.

## Integration Points
The generated `BUILD_TRIPLE` environment variable is available to the bootstrap crate at compile time. This fills a gap because `HOST` is normally only available to build scripts.

## Risks
If Cargo stops supplying `HOST`, the unwrap will panic and bootstrap will not build. Any code consuming `BUILD_TRIPLE` assumes it reflects the build host, not an arbitrary target.

## Test/Build Signals
The relevant signal is a successful `cargo build` of `src/bootstrap`. Rebuilding should rerun the script only when `build.rs` changes.
