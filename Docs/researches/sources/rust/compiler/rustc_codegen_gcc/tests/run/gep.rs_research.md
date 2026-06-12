# Research: sources/rust/compiler/rustc_codegen_gcc/tests/run/gep.rs

## Purpose

`gep.rs` is a rustc_codegen_gcc run-test fixture focused on pointer offset/address computation similar to LLVM GEP behavior. It compiles a small Rust program with the GCC backend and then validates behavior by process exit status, assertions, or observable side effects.

## Important APIs/Data Structures

The file creates pointers into aggregate or array data and reads/writes through computed addresses.

## Control Flow

`main` performs address calculations and validates the reached value.

## Dependencies

The fixture is driven by the GCC backend `lang_tester` harness, normally with `mini_core` for no-std style tests or with `std` for host-only checks. It depends on standard pointer operations; non-master harnesses currently filter this file out according to harness code.

## Integration Points

The file integrates through `tests/run`, where it is compiled in debug and release modes by the harness. For cross targets, the same executable path can be copied into the configured VM/chroot runner.

## Risks

Pointer arithmetic exposes layout, alignment, and element-size mistakes, and is especially sensitive on cross targets.

## Test/Build Signals

The leading `// Compiler:` and `// Run-time:` comments are the main test contract. Passing signals are successful compilation and the expected runtime status; failures point to ABI, lowering, optimizer, or platform-runner regressions depending on the fixture.
