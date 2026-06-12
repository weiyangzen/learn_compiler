# Research: sources/rust/compiler/rustc_codegen_cranelift/build_system/tests.rs

## Purpose

`tests.rs` defines and runs cg_clif's local example, sysroot, external-crate, and portable-simd test suites.

## Important APIs/Data Structures

Important structures are `TestCase`, `TestCaseCmd`, `TestRunner`, suites `NO_SYSROOT_SUITE`, `BASE_SYSROOT_SUITE`, `EXTENDED_SYSROOT_SUITE`, external `GitRepo` constants for rand and regex, `CargoProject` constants, and `run_tests`.

## Control Flow

`run_tests` locates rust-src, optionally builds a no-sysroot compiler and runs mini-core tests, then optionally builds the requested sysroot and runs base and extended suites based on `config.txt` and `--skip-test`. `TestRunner::run_testsuite` filters disabled or unsupported tests, opens log groups, and dispatches to rustc builds, binary execution, JIT invocation, or custom cargo-based tests.

## Dependencies

Dependencies include examples in `example/`, sysroot source, `build_sysroot`, `config`, `apply_patches`, external rand/regex downloads, portable-simd and sysroot test patches, runner/linker configuration, and `spawn_and_wait`.

## Integration Points

It integrates with `main.rs` via the `test` command, with `config.txt` for suite selection, with `build_sysroot.rs` for compilers, and with `prepare.rs` for patched external code.

## Risks

Risks include stale test configuration names, platform-specific JIT support, cross-compilation behavior that builds but cannot run tests, fragile example output paths, and broad custom test commands that can hide failures until runtime.

## Test/Build Signals

Signals are successful `./y.sh test`, explicit `[SKIP]` or grouped logs per case, example binaries under the build example directory, external crate test/build success, and no unexpected test execution when config entries are commented out.
