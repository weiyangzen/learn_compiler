# Research: sources/rust-bindgen/bindgen/build.rs

## Purpose
`build.rs` records the Cargo target triple for later crate use and tells Cargo which libclang-related environment variables should trigger a rebuild.

## Important APIs/Data Structures
- `main()` is the build script entry point.
- `OUT_DIR` selects the generated-file destination.
- `host-target.txt` stores the current `TARGET` environment variable.
- `cargo:rerun-if-env-changed=...` directives declare rebuild triggers for libclang and bindgen clang-argument configuration.

## Control Flow
The script reads `OUT_DIR`, creates `host-target.txt` inside it, writes the Cargo `TARGET` value, then prints rerun directives for `LLVM_CONFIG_PATH`, `LIBCLANG_PATH`, `LIBCLANG_STATIC_PATH`, `BINDGEN_EXTRA_CLANG_ARGS`, and two target-specific variants of `BINDGEN_EXTRA_CLANG_ARGS`.

## Dependencies
- Uses only standard library environment, filesystem, IO, and path APIs.
- Relies on Cargo-provided `OUT_DIR` and `TARGET` variables.
- Coordinates indirectly with `clang_sys` by tracking the same libclang location variables.

## Integration Points
- `host-target.txt` is a generated build artifact available to the crate at compile time through `OUT_DIR`.
- Rerun directives ensure bindgen is rebuilt when libclang discovery or extra clang arguments change.
- Target-specific extra clang argument variables cover both raw target triples and underscore-normalized target names.

## Risks
- The script unwraps all environment and file operations, so missing Cargo variables or unwritable `OUT_DIR` fail the build immediately.
- It assumes the target triple is valid as a suffix in a Cargo rerun directive.
- The script tracks selected libclang-related variables but does not validate their values.

## Test/Build Signals
- Successful build-script execution creates `host-target.txt` containing the Cargo target triple.
- Cargo should rerun the build script when any printed environment variable changes.
- Failures appear as build-script panics during crate compilation.
