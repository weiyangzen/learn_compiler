# Research: sources/rust/compiler/rustc_codegen_gcc/tests/run/structs.rs

## Purpose

`structs.rs` is a rustc_codegen_gcc run-test fixture focused on struct construction and field projection. It compiles a small Rust program with the GCC backend and then validates behavior by process exit status, assertions, or observable side effects.

## Important APIs/Data Structures

The fixture defines a struct, initializes fields, and uses a C ABI `main` with optional libc printing.

## Control Flow

`main` constructs the struct, reads fields, and returns or prints expected values.

## Dependencies

The fixture is driven by the GCC backend `lang_tester` harness, normally with `mini_core` for no-std style tests or with `std` for host-only checks. It depends on `mini_core`, local struct layout, and libc declarations used for output.

## Integration Points

The file integrates through `tests/run`, where it is compiled in debug and release modes by the harness. For cross targets, the same executable path can be copied into the configured VM/chroot runner.

## Risks

Struct tests expose field order, padding, alignment, and projection codegen mistakes.

## Test/Build Signals

The leading `// Compiler:` and `// Run-time:` comments are the main test contract. Passing signals are successful compilation and the expected runtime status; failures point to ABI, lowering, optimizer, or platform-runner regressions depending on the fixture.
