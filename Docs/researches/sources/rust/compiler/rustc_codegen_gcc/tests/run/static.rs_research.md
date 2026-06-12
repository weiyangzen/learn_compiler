# Research: sources/rust/compiler/rustc_codegen_gcc/tests/run/static.rs

## Purpose

`static.rs` is a rustc_codegen_gcc run-test fixture focused on static item definition, initialization, and access. It compiles a small Rust program with the GCC backend and then validates behavior by process exit status, assertions, or observable side effects.

## Important APIs/Data Structures

The fixture defines static data, accesses it from helpers and `main`, and may use libc printing.

## Control Flow

`main` reads or writes static locations and validates values across calls.

## Dependencies

The fixture is driven by the GCC backend `lang_tester` harness, normally with `mini_core` for no-std style tests or with `std` for host-only checks. It depends on `mini_core`, global symbol declaration, and platform object/linker behavior.

## Integration Points

The file integrates through `tests/run`, where it is compiled in debug and release modes by the harness. For cross targets, the same executable path can be copied into the configured VM/chroot runner.

## Risks

Static tests catch global predefinition, initializer emission, symbol visibility, and address calculation problems.

## Test/Build Signals

The leading `// Compiler:` and `// Run-time:` comments are the main test contract. Passing signals are successful compilation and the expected runtime status; failures point to ABI, lowering, optimizer, or platform-runner regressions depending on the fixture.
