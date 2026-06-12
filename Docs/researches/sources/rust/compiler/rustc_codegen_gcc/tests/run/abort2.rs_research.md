# Research: sources/rust/compiler/rustc_codegen_gcc/tests/run/abort2.rs

## Purpose

`abort2.rs` is a rustc_codegen_gcc run-test fixture focused on direct lowering of `intrinsics::abort` from `main`. It compiles a small Rust program with the GCC backend and then validates behavior by process exit status, assertions, or observable side effects.

## Important APIs/Data Structures

The fixture uses `mini_core` and calls `intrinsics::abort()` directly from a C ABI `main`.

## Control Flow

The executable enters `main`, invokes the abort intrinsic, and should terminate with the expected non-success status.

## Dependencies

The fixture is driven by the GCC backend `lang_tester` harness, normally with `mini_core` for no-std style tests or with `std` for host-only checks. It depends on `mini_core` and backend support for the abort intrinsic.

## Integration Points

The file integrates through `tests/run`, where it is compiled in debug and release modes by the harness. For cross targets, the same executable path can be copied into the configured VM/chroot runner.

## Risks

The risk is treating abort as a normal call or returning from a diverging intrinsic, which can produce incorrect runtime status or invalid control flow.

## Test/Build Signals

The leading `// Compiler:` and `// Run-time:` comments are the main test contract. Passing signals are successful compilation and the expected runtime status; failures point to ABI, lowering, optimizer, or platform-runner regressions depending on the fixture.
