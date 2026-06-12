# Research: sources/rust/compiler/rustc_codegen_gcc/tests/run/array.rs

## Purpose

`array.rs` is a rustc_codegen_gcc run-test fixture focused on array layout, indexing, and value movement. It compiles a small Rust program with the GCC backend and then validates behavior by process exit status, assertions, or observable side effects.

## Important APIs/Data Structures

The fixture uses fixed-size arrays in a small no-std style program with a C ABI `main`.

## Control Flow

`main` constructs arrays, accesses elements, and returns a status derived from expected values.

## Dependencies

The fixture is driven by the GCC backend `lang_tester` harness, normally with `mini_core` for no-std style tests or with `std` for host-only checks. It depends on `mini_core` array support and backend aggregate layout.

## Integration Points

The file integrates through `tests/run`, where it is compiled in debug and release modes by the harness. For cross targets, the same executable path can be copied into the configured VM/chroot runner.

## Risks

Array indexing and aggregate initialization can expose wrong element offsets, incorrect GEP lowering, or zero-sized/large-array edge cases.

## Test/Build Signals

The leading `// Compiler:` and `// Run-time:` comments are the main test contract. Passing signals are successful compilation and the expected runtime status; failures point to ABI, lowering, optimizer, or platform-runner regressions depending on the fixture.
