# Research: sources/rust/compiler/rustc_codegen_gcc/tests/run/exit_code.rs

## Purpose

`exit_code.rs` is a rustc_codegen_gcc run-test fixture focused on propagation of a specific `main` return code. It compiles a small Rust program with the GCC backend and then validates behavior by process exit status, assertions, or observable side effects.

## Important APIs/Data Structures

The fixture returns a selected code from a C ABI `main`.

## Control Flow

The harness observes the process status and compares it with the header expectation.

## Dependencies

The fixture is driven by the GCC backend `lang_tester` harness, normally with `mini_core` for no-std style tests or with `std` for host-only checks. It depends on `mini_core` and the host or VM process runner preserving low exit-code bits.

## Integration Points

The file integrates through `tests/run`, where it is compiled in debug and release modes by the harness. For cross targets, the same executable path can be copied into the configured VM/chroot runner.

## Risks

Exit-code tests can fail from ABI issues or runner differences that mask/truncate process status.

## Test/Build Signals

The leading `// Compiler:` and `// Run-time:` comments are the main test contract. Passing signals are successful compilation and the expected runtime status; failures point to ABI, lowering, optimizer, or platform-runner regressions depending on the fixture.
