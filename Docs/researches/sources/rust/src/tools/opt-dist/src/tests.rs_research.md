# Research: sources/rust/src/tools/opt-dist/src/tests.rs

## Purpose
This module smoke-tests optimized dist artifacts by unpacking produced toolchain archives, composing an extracted sysroot, generating a temporary bootstrap configuration, and running selected test suites against the optimized compiler.

## Important APIs/Data Structures
`run_tests(env: &Environment)` is the public entry point. Helpers include `with_backed_up_file`, `find_dist_version`, and `version_to_channel`. The generated `bootstrap.toml` points build rustc/cargo to extracted dist binaries and configures external LLVM through `llvm-config`.

## Control Flow
`run_tests` locates `build/dist`, unpacks rustc, std, cargo, rust-src, and optional Cranelift archives, copies std libraries and sources into the extracted rustc sysroot, validates `rustc`, `cargo`, and `llvm-config`, writes a temporary `bootstrap.toml`, then runs `x.py test --stage 0` for selected suites plus skipped-test filters. The original config is restored after the command.

## Dependencies
It uses `Environment`, `executable_extension`, `exec::cmd`, and `utils::io::{copy_directory, find_file_in_dir, unpack_archive}`. External dependencies are tar.xz dist artifacts, `x.py`, bootstrap test infrastructure, and filesystem layout in `build/dist`.

## Integration Points
The smoke test is called from `main.rs` after final dist assembly. It integrates with compiletest through `COMPILETEST_ENABLE_DIST_TESTS=1` and with optimized artifacts by using them as a stage0 compiler.

## Risks
`with_backed_up_file` restores only on normal return after `func`; process aborts or panics before restoration can leave `bootstrap.toml` modified. Archive naming is inferred from `reproducible-artifacts-*`; unexpected dist layouts break version discovery. The test set is broad enough to be slow.

## Test/Build Signals
Success means all selected `x.py test` suites pass under the extracted optimized compiler. Assertions verify extracted executable and `llvm-config` paths before test execution.
