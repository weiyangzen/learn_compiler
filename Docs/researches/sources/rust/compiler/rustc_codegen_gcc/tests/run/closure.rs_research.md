# Research: sources/rust/compiler/rustc_codegen_gcc/tests/run/closure.rs

## Purpose

`closure.rs` is a rustc_codegen_gcc run-test fixture focused on closure capture and call lowering. It compiles a small Rust program with the GCC backend and then validates behavior by process exit status, assertions, or observable side effects.

## Important APIs/Data Structures

The file creates closures in a small program using `mini_core` and calls them from `main`.

## Control Flow

`main` constructs captured values, invokes closure call shims, and returns based on the computed result.

## Dependencies

The fixture is driven by the GCC backend `lang_tester` harness, normally with `mini_core` for no-std style tests or with `std` for host-only checks. It depends on `mini_core` and rustc-generated closure environment layouts.

## Integration Points

The file integrates through `tests/run`, where it is compiled in debug and release modes by the harness. For cross targets, the same executable path can be copied into the configured VM/chroot runner.

## Risks

Closure tests expose environment struct layout, capture mode, call ABI, and shim generation mistakes.

## Test/Build Signals

The leading `// Compiler:` and `// Run-time:` comments are the main test contract. Passing signals are successful compilation and the expected runtime status; failures point to ABI, lowering, optimizer, or platform-runner regressions depending on the fixture.
