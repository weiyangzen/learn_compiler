# Research: sources/rust/compiler/rustc_codegen_gcc/tests/run/float.rs

## Purpose

`float.rs` is a rustc_codegen_gcc run-test fixture focused on primitive floating-point arithmetic. It compiles a small Rust program with the GCC backend and then validates behavior by process exit status, assertions, or observable side effects.

## Important APIs/Data Structures

The file uses a local `check!` macro and `assert_eq!`-style comparisons for float expressions.

## Control Flow

`main` evaluates f32/f64 operations and asserts the expected values.

## Dependencies

The fixture is driven by the GCC backend `lang_tester` harness, normally with `mini_core` for no-std style tests or with `std` for host-only checks. It depends on standard assertion support and target float lowering.

## Integration Points

The file integrates through `tests/run`, where it is compiled in debug and release modes by the harness. For cross targets, the same executable path can be copied into the configured VM/chroot runner.

## Risks

Risks include wrong float type selection, arithmetic opcode mapping, rounding, or constant generation.

## Test/Build Signals

The leading `// Compiler:` and `// Run-time:` comments are the main test contract. Passing signals are successful compilation and the expected runtime status; failures point to ABI, lowering, optimizer, or platform-runner regressions depending on the fixture.
