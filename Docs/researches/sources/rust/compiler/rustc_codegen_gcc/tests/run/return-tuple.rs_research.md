# Research: sources/rust/compiler/rustc_codegen_gcc/tests/run/return-tuple.rs

## Purpose

`return-tuple.rs` is a rustc_codegen_gcc run-test fixture focused on returning tuple aggregates from functions. It compiles a small Rust program with the GCC backend and then validates behavior by process exit status, assertions, or observable side effects.

## Important APIs/Data Structures

The fixture defines functions returning tuples and a C ABI `main` that consumes tuple fields.

## Control Flow

`main` calls tuple-returning helpers, projects fields, and returns based on expected values.

## Dependencies

The fixture is driven by the GCC backend `lang_tester` harness, normally with `mini_core` for no-std style tests or with `std` for host-only checks. It depends on `mini_core` and aggregate return ABI handling.

## Integration Points

The file integrates through `tests/run`, where it is compiled in debug and release modes by the harness. For cross targets, the same executable path can be copied into the configured VM/chroot runner.

## Risks

Tuple returns expose scalar-pair, memory return, and field projection mismatches between rustc layout and GCC types.

## Test/Build Signals

The leading `// Compiler:` and `// Run-time:` comments are the main test contract. Passing signals are successful compilation and the expected runtime status; failures point to ABI, lowering, optimizer, or platform-runner regressions depending on the fixture.
