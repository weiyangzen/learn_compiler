# Research: sources/rust/compiler/rustc_codegen_gcc/tests/run/slice.rs

## Purpose

`slice.rs` is a rustc_codegen_gcc run-test fixture focused on slice fat-pointer construction, length metadata, and indexing. It compiles a small Rust program with the GCC backend and then validates behavior by process exit status, assertions, or observable side effects.

## Important APIs/Data Structures

The fixture builds slices from arrays and reads elements/lengths from a C ABI `main`.

## Control Flow

`main` creates a slice value, uses its data pointer and metadata through normal Rust operations, and returns success on expected values.

## Dependencies

The fixture is driven by the GCC backend `lang_tester` harness, normally with `mini_core` for no-std style tests or with `std` for host-only checks. It depends on `mini_core` and backend scalar-pair handling for fat pointers.

## Integration Points

The file integrates through `tests/run`, where it is compiled in debug and release modes by the harness. For cross targets, the same executable path can be copied into the configured VM/chroot runner.

## Risks

Slice tests expose wrong metadata type, pointer element type, dynamic-size layout, or bounds/index lowering issues.

## Test/Build Signals

The leading `// Compiler:` and `// Run-time:` comments are the main test contract. Passing signals are successful compilation and the expected runtime status; failures point to ABI, lowering, optimizer, or platform-runner regressions depending on the fixture.
