# Research: sources/rust/compiler/rustc_codegen_gcc/.github/workflows/gcc12.yml

## Purpose
This workflow checks compatibility with system `libgccjit` 12.

## Important APIs/Data Structures
It sets `TEST_FLAGS` to panic-abort options and `GCC_EXEC_PREFIX` for linker plugin lookup. The build matrix lists several test command groups, but most test-running steps are commented out.

## Control Flow
The active path checks out code, sets up Rust, installs required packages including `libgccjit-12-dev`, writes a GCC 12 `config.toml`, prepares libcore with GCC12 patches, and builds with `--no-default-features --sysroot-panic-abort`.

## Dependencies
It depends on Ubuntu 24.04 packages, rustup, Cargo, `./y.sh`, and the build system's `prepare` and `build` commands.

## Integration Points
It tests the no-default-features path and GCC 12 compatibility separate from the main GCC 15-based CI.

## Risks
Most of the intended test steps are disabled, so this workflow is currently closer to a build smoke test. It relies on `GCC_EXEC_PREFIX` to work around linker-plugin lookup.

## Test/Build Signals
The active signal is successful backend build under GCC 12 with panic-abort sysroot settings. Re-enabled test commands would broaden coverage to std, libcore, and rustc test slices.
