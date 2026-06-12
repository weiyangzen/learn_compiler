# Research: sources/rust/compiler/rustc_codegen_gcc/tests/run/core-float.rs

## Purpose

`core-float.rs` is a rustc_codegen_gcc run-test fixture focused on core floating-point APIs and arithmetic behavior. It compiles a small Rust program with the GCC backend and then validates behavior by process exit status, assertions, or observable side effects.

## Important APIs/Data Structures

The file exercises floating-point operations or methods using `core`/`std` assertions.

## Control Flow

Runtime flow computes float expressions and checks expected results, including edge cases represented in the source.

## Dependencies

The fixture is driven by the GCC backend `lang_tester` harness, normally with `mini_core` for no-std style tests or with `std` for host-only checks. It depends on the target floating-point ABI and the Rust core float implementation available in the test sysroot.

## Integration Points

The file integrates through `tests/run`, where it is compiled in debug and release modes by the harness. For cross targets, the same executable path can be copied into the configured VM/chroot runner.

## Risks

Float tests are sensitive to libgccjit type widths, target math semantics, NaN/sign behavior, and optimization differences.

## Test/Build Signals

The leading `// Compiler:` and `// Run-time:` comments are the main test contract. Passing signals are successful compilation and the expected runtime status; failures point to ABI, lowering, optimizer, or platform-runner regressions depending on the fixture.
