# Research: sources/rust/library/compiler-builtins/ci/run.sh

## Purpose
This is the main per-target CI script for compiler-builtins and libm validation.

## Important APIs/Data Structures
Important variables include `target`, `test_runner`, `profile_flag`, `test_builtins`, `symcheck`, `symcheck_cb_args`, `mflags`, and helper function `run_intrinsics_test`.

## Control Flow
The script defaults to the host target, installs targets in container-controlled environments, chooses nextest when available, runs `builtins-test` across debug/release/C/no-default/bench combinations, runs symbol-check on compiler-builtins feature combinations, verifies intrinsic presence with `builtins-test-intrinsics`, checks LTO no-panic conditions, and then runs libm checks/tests unless `MAY_SKIP_LIBM_CI` allows skipping.

## Dependencies
It depends on Bash, Cargo/nextest, rustup when container Rust is used, `symbol-check`, `builtins-test`, `builtins-test-intrinsics`, `libm`, `libm-test`, and target-specific MPFR/musl support.

## Integration Points
`run-docker.sh` invokes this script inside target containers. It coordinates the workspace-level contract among compiler-builtins, libm, symbol-check, and intrinsic coverage.

## Risks
Target-specific branches are dense: Windows, wasm, thumb, PPC, and build-only targets all change behavior. Skipping libm CI is PR-gated by `ci-util.py`; setting it incorrectly can miss regressions. Nextest config workarounds must preserve target-dir isolation.

## Test/Build Signals
This script is the broadest CI signal. It exercises feature/profile combinations, duplicate/undefined symbol checks, intrinsic runtime checks, libm tests/benches, doctests, and no-panic release-opt builds.
