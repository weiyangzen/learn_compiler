# Research: sources/rust/compiler/rustc_codegen_gcc/tests/run/asm.rs

## Purpose

`asm.rs` is a rustc_codegen_gcc run-test fixture focused on inline assembly operands, clobbers, outputs, and architecture-specific syntax accepted by the GCC backend. It compiles a small Rust program with the GCC backend and then validates behavior by process exit status, assertions, or observable side effects.

## Important APIs/Data Structures

The file uses `std::arch::asm` forms with input/output operands and checks the produced values in Rust.

## Control Flow

Runtime flow executes assembly snippets, captures outputs, and asserts or returns based on the expected register/memory effects.

## Dependencies

The fixture is driven by the GCC backend `lang_tester` harness, normally with `mini_core` for no-std style tests or with `std` for host-only checks. It depends on host architecture support for the assembly templates and rustc's inline assembly frontend.

## Integration Points

The file integrates through `tests/run`, where it is compiled in debug and release modes by the harness. For cross targets, the same executable path can be copied into the configured VM/chroot runner.

## Risks

Inline assembly is target-specific and sensitive to register constraints, lateout/inout handling, clobbers, and string emission through libgccjit.

## Test/Build Signals

The leading `// Compiler:` and `// Run-time:` comments are the main test contract. Passing signals are successful compilation and the expected runtime status; failures point to ABI, lowering, optimizer, or platform-runner regressions depending on the fixture.
