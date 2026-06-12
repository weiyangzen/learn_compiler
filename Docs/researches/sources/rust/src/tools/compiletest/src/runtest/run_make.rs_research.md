# Research: sources/rust/src/tools/compiletest/src/runtest/run_make.rs

## Purpose
This module runs modern `run-make` tests. It builds each fixture's `rmake.rs` recipe as a standalone binary linked to `run_make_support`, mirrors fixture inputs into a temporary output tree, and executes the recipe with a controlled toolchain environment.

## Important APIs/Data Structures
- `TestCx::run_rmake_test` is the full build-and-run pipeline.
- The per-test output tree contains the recipe binary at the base directory and mutable fixture files under `rmake_out`.
- `ProcRes` wraps failing recipe output for compiletest diagnostics.
- Environment variables such as `RUSTC`, `RUSTDOC`, `CARGO`, `TARGET`, `SOURCE_ROOT`, `BUILD_ROOT`, `LLVM_BIN_DIR`, and `RUSTC_BLESS_TEST` are the recipe API.

## Control Flow
The runner removes and recreates the base output directory, copies all fixture inputs except `rmake.rs` into `rmake_out`, computes paths to the prebuilt `run_make_support` rlib and dependency directories, and compiles the recipe with stage0 rustc under `RUSTC_BOOTSTRAP=-1`. It then prepares dynamic-library search paths, injects tool locations and target metadata, removes ambient `RUSTFLAGS`, sets platform/compiler env vars, spawns the recipe in `rmake_out`, reads stdout/stderr with `read2_abbreviated`, and fails if the recipe exits unsuccessfully.

## Dependencies
The module depends on `build_helper` filesystem helpers, `camino`, `walkdir`, `std::env`, `std::fs`, `std::process`, `disable_error_reporting`, and utility functions `copy_dir_all` and `dylib_env_var`.

## Integration Points
It is dispatched by `TestMode::RunMake` and also supports `RunMakeCargo` and `BuildStd` suite-specific env injection. It bridges compiletest with the separate `run_make_support` library and with external tools used by recipes.

## Risks
- The layout of bootstrap tool artifacts is assumed explicitly; changes to `bootstrap-tools` output paths can break recipe compilation.
- Environment construction is extensive and platform-sensitive, especially for MSVC/MSYS, musl, remote runners, and dynamic library paths.
- Fixture copying must preserve directory structure while avoiding the recipe source itself.
- Recipe execution can produce large output, so truncation can obscure details if a recipe is too noisy.

## Test/Build Signals
Passing tests require successful `rmake.rs` compilation and successful recipe execution. In bless mode, `RUSTC_BLESS_TEST` is a key signal that recipe support should update source snapshots rather than copied outputs.
