# Research: sources/rust/compiler/rustc_codegen_gcc/build_system/src/test.rs

## Purpose

`test.rs` implements the build-system `test` subcommand. It builds the backend when needed, prepares the test environment, and runs local examples, sysroot tests, rustc compiletest suites, assembly tests, no-builtins checks, and selected external crate tests.

## Important APIs and Data Structures

- `run()` is the subcommand entry point.
- `TestArg` stores runner selections, config flags, sysroot features, split-test options, and forwarded test args.
- `get_runners()` maps command-line runner flags to runner functions.
- Runner functions include `mini_tests`, `std_tests`, `build_sysroot`, `test_libcore`, `extended_*`, `cargo_tests`, `asm_tests`, `no_builtins_tests`, and rustc suite variants.
- `test_rustc_inner()` centralizes rustc checkout setup, test filtering, compiletest invocation, and backend argument wiring.

## Control Flow

`run()` parses options, resolves GCC unless system GCC is requested, builds the backend if no prebuilt backend path was supplied, sets up `ConfigInfo`, then either runs the full default sequence or only selected runners. The full sequence cleans the target area, builds mini-core examples, builds the sysroot, compiles and runs std/alloc examples, runs libcore and extended external tests, runs cargo tests, checks no-builtins object output with `nm`, and invokes rustc run-make/run-make-cargo/ui suites.

## Dependencies

This file depends on `build`, `ConfigInfo`, `Channel`, and many `utils` helpers for command execution, cloning, directory walking, argument splitting, and rustc version checks. It also depends on external tools and repositories: Cargo, rustup, git, x.py, FileCheck, nm, bash, qemu/chroot for VM targets, and the Rust repository checkout.

## Integration Points

The test runner compiles the example files in this work item, consumes the prepared sysroot from `prepare.rs`, uses backend paths computed by `ConfigInfo`, and filters rustc test suites using local failing-test lists. It is the primary validation harness for backend changes.

## Risks

The file mutates cloned Rust test trees by deleting or restoring tests, so interrupted runs can leave dirty test checkouts. Test splitting logic removes selected files after computing sorted partitions and must be interpreted carefully. External tool availability affects specific runners. `contains_ui_error_patterns()` uses textual heuristics to classify tests, so rustc test format changes can alter the included set. Some runner combinations are gated by GCC master branch assumptions.

## Test and Build Signals

Signals include successful selected runners such as `--mini-tests`, `--std-tests`, `--test-libcore`, `--no-builtins-tests`, and rustc suite runners. Build-only mode should stop after backend compilation. The no-builtins runner expects `nm` output to omit `memset` for `#![no_builtins]` and include it otherwise.
