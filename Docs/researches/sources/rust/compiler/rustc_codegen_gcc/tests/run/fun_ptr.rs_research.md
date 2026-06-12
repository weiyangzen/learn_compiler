# Research: sources/rust/compiler/rustc_codegen_gcc/tests/run/fun_ptr.rs

## Purpose

`fun_ptr.rs` is a rustc_codegen_gcc run-test fixture focused on function pointer creation and indirect calls. It compiles a small Rust program with the GCC backend and then validates behavior by process exit status, assertions, or observable side effects.

## Important APIs/Data Structures

The fixture defines functions, stores or passes function pointers, and calls them from a C ABI `main`.

## Control Flow

`main` obtains a function pointer, invokes it indirectly, and returns based on the result.

## Dependencies

The fixture is driven by the GCC backend `lang_tester` harness, normally with `mini_core` for no-std style tests or with `std` for host-only checks. It depends on `mini_core` and backend function pointer type construction.

## Integration Points

The file integrates through `tests/run`, where it is compiled in debug and release modes by the harness. For cross targets, the same executable path can be copied into the configured VM/chroot runner.

## Risks

The main risks are wrong function pointer ABI, missing declaration lookup, or incorrect indirect-call operand typing.

## Test/Build Signals

The leading `// Compiler:` and `// Run-time:` comments are the main test contract. Passing signals are successful compilation and the expected runtime status; failures point to ABI, lowering, optimizer, or platform-runner regressions depending on the fixture.
