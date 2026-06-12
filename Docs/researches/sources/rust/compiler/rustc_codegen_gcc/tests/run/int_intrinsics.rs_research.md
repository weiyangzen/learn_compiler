# Research: sources/rust/compiler/rustc_codegen_gcc/tests/run/int_intrinsics.rs

## Purpose

`int_intrinsics.rs` is a rustc_codegen_gcc run-test fixture focused on integer intrinsics such as saturating or bit-manipulation operations. It compiles a small Rust program with the GCC backend and then validates behavior by process exit status, assertions, or observable side effects.

## Important APIs/Data Structures

The fixture enables intrinsic features, declares rustc intrinsics, uses `black_box`, and exposes a C ABI `main`.

## Control Flow

`main` calls the intrinsics with selected values and returns success when results match expectations.

## Dependencies

The fixture is driven by the GCC backend `lang_tester` harness, normally with `mini_core` for no-std style tests or with `std` for host-only checks. It depends on `std::intrinsics`, nightly intrinsic declarations, and backend intrinsic lowering.

## Integration Points

The file integrates through `tests/run`, where it is compiled in debug and release modes by the harness. For cross targets, the same executable path can be copied into the configured VM/chroot runner.

## Risks

Intrinsic lowering can differ from ordinary integer operations, especially for overflow flags, bit counts, and target helper calls.

## Test/Build Signals

The leading `// Compiler:` and `// Run-time:` comments are the main test contract. Passing signals are successful compilation and the expected runtime status; failures point to ABI, lowering, optimizer, or platform-runner regressions depending on the fixture.
