# Research: sources/rust/compiler/rustc_codegen_gcc/tests/run/assign.rs

## Purpose

`assign.rs` is a rustc_codegen_gcc run-test fixture focused on assignment to locals and fields in a mini_core program. It compiles a small Rust program with the GCC backend and then validates behavior by process exit status, assertions, or observable side effects.

## Important APIs/Data Structures

The fixture exposes `extern "C" fn main`, mutates local variables or aggregate fields, and prints through libc in some paths.

## Control Flow

`main` performs assignments and returns success after the final values match expectations.

## Dependencies

The fixture is driven by the GCC backend `lang_tester` harness, normally with `mini_core` for no-std style tests or with `std` for host-only checks. It depends on `mini_core` and C ABI/libc declarations used by the fixture.

## Integration Points

The file integrates through `tests/run`, where it is compiled in debug and release modes by the harness. For cross targets, the same executable path can be copied into the configured VM/chroot runner.

## Risks

Assignment tests catch store ordering, local allocation, mutability, and field-addressing mistakes.

## Test/Build Signals

The leading `// Compiler:` and `// Run-time:` comments are the main test contract. Passing signals are successful compilation and the expected runtime status; failures point to ABI, lowering, optimizer, or platform-runner regressions depending on the fixture.
