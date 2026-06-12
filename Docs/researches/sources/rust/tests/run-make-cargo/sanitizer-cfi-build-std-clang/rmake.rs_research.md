# Research: sources/rust/tests/run-make-cargo/sanitizer-cfi-build-std-clang/rmake.rs

## Purpose

`sources/rust/tests/run-make-cargo/sanitizer-cfi-build-std-clang/rmake.rs` is the run-make recipe for the `sanitizer-cfi-build-std-clang` compiler test. It drives rustc, Cargo, native tools, or emulators to validate behavior that is too target-specific or multi-step for a single UI test.

## Important APIs and Data Structures

- Helper calls include `target`, `cmd`.
- Local Rust items include function `clang_path`, function `fuse_ld_path`, function `run_and_expect_cfi_abort`, function `run_and_expect_cfi_not_abort`, function `main`.
- Feature gates or tool APIs are the stable run-make support APIs visible in the file.

## Control Flow

Compiletest builds and executes `main` from this recipe. The recipe constructs commands, sets arguments or environment, runs compiler/tool invocations, and checks exit status, stdout, stderr, files, symbols, or object metadata according to the scenario.

## Dependencies

Dependencies are the `run_make_support` crate, rustc and Cargo from the test toolchain, adjacent test inputs in the same directory, and any native tools mentioned in the command sequence.

## Integration Points

It integrates with compiletest's `run-make` or `run-make-cargo` harness. Adjacent Rust, C, C++, assembly, Cargo, and lock files provide the inputs that this recipe compiles or inspects.

## Risks

Risks include target-specific assumptions, host tool availability, brittle stderr/stdout matching, and accidental changes to command flags that make the test stop covering the intended compiler behavior.

## Test and Build Signals

Signals are the `sanitizer-cfi-build-std-clang` run-make test passing, expected command failures occurring where asserted, and generated artifacts matching the recipe's file, symbol, or output checks.
