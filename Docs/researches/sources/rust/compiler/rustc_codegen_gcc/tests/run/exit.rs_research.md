# Research: sources/rust/compiler/rustc_codegen_gcc/tests/run/exit.rs

## Purpose

`exit.rs` is a rustc_codegen_gcc run-test fixture focused on basic process exit through the `main` return path. It compiles a small Rust program with the GCC backend and then validates behavior by process exit status, assertions, or observable side effects.

## Important APIs/Data Structures

The file defines a C ABI `main` that returns a deterministic integer status.

## Control Flow

Runtime flow is a straight-line return from `main` to the process runner.

## Dependencies

The fixture is driven by the GCC backend `lang_tester` harness, normally with `mini_core` for no-std style tests or with `std` for host-only checks. It depends on `mini_core` and platform process status conventions.

## Integration Points

The file integrates through `tests/run`, where it is compiled in debug and release modes by the harness. For cross targets, the same executable path can be copied into the configured VM/chroot runner.

## Risks

Incorrect integer return ABI or startup glue can produce the wrong observed status.

## Test/Build Signals

The leading `// Compiler:` and `// Run-time:` comments are the main test contract. Passing signals are successful compilation and the expected runtime status; failures point to ABI, lowering, optimizer, or platform-runner regressions depending on the fixture.
