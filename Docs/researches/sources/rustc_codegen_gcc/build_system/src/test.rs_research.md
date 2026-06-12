# Research: sources/rustc_codegen_gcc/build_system/src/test.rs

## Purpose
This file implements the `test` command for `rustc_codegen_gcc`. It builds the backend, cleans outputs, builds mini and sysroot examples, runs std/libcore/project tests, filters upstream rustc tests, supports cross-run execution in a VM, and exposes named runner subsets for CI.

## Important APIs/Data Structures
`Env` is a string map of environment variables. `Runner` and `Runners` map CLI flags to test functions. `TestArg` stores selected runners, build flags, backend/sysroot config, partitioning options, forwarded test args, sysroot features, and behavior flags. Important functions include `get_runners`, `TestArg::new`, `build_if_no_backend`, `mini_tests`, `std_tests`, `build_sysroot`, `setup_rustc`, `test_rustc_inner`, `run_cargo_command`, `maybe_run_command_in_vm`, and `run_all`.

## Control Flow
`run()` parses `TestArg`, optionally sets up libgccjit, builds the backend unless an external backend is supplied, exits for `--build-only`, then calls `ConfigInfo::setup`. Without explicit runners it executes `run_all`; otherwise it runs each selected runner. Upstream rust tests are cloned under `build/rust`, checked out to the active rustc commit when known, configured with GCC as a codegen backend, filtered by callback functions, optionally partitioned, and run with `x.py test`.

## Dependencies
The module depends on `build`, `ConfigInfo`, utility command functions, git clone helpers, rustc version data, `rustup`, `cargo`, `x.py`, `nm`, `find`, `diff`, `sudo`, `chroot`, and QEMU for VM execution. It also reads local allow/fail lists such as `tests/failing-ui-tests.txt`.

## Integration Points
`main.rs` dispatches the `test` command here. `ConfigInfo` provides rustc invocations and environment flags. `prepare.rs` creates sysroot and external project inputs that several runners expect. Example files in `example/` are compiled directly by `mini_tests` and `std_tests`.

## Risks
The test harness mutates cloned repositories and deletes tests to shape upstream suites, so it should operate only in disposable clone directories. The UI partitioning code appears to remove files selected by `skip(start).take(count)`, which is worth reviewing because it may run the complement of the intended shard. VM execution assumes a specific `vm/home` chroot layout and `qemu-m68k-static`. Many tests are gated on "GCC master" by `no_default_features`, so feature selection changes coverage.

## Test/Build Signals
Named runner flags such as `--mini-tests`, `--std-tests`, `--test-rustc`, and `--cargo-tests` provide targeted signals. Build failures show through command errors; semantic failures show through assertions in compiled examples, rustc compiletest failures, mismatched regex output diffs, or `nm` containing/missing `memset` in no-builtins checks.
