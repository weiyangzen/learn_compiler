# Research: sources/rust/compiler/rustc_codegen_gcc/tests/run/packed_u128.rs

## Purpose

`packed_u128.rs` is a rustc_codegen_gcc run-test fixture focused on access to a `u128` field inside a packed struct. It compiles a small Rust program with the GCC backend and then validates behavior by process exit status, assertions, or observable side effects.

## Important APIs/Data Structures

The fixture defines `#[repr(packed(1))]` data with a `u128`, uses `black_box`, and exposes no-mangle helpers and `main`.

## Control Flow

`main` constructs packed data and calls helpers so the backend must load/store the wide unaligned field correctly.

## Dependencies

The fixture is driven by the GCC backend `lang_tester` harness, normally with `mini_core` for no-std style tests or with `std` for host-only checks. It depends on `mini_core`, 128-bit integer support, and packed layout rules.

## Integration Points

The file integrates through `tests/run`, where it is compiled in debug and release modes by the harness. For cross targets, the same executable path can be copied into the configured VM/chroot runner.

## Risks

Packed wide fields are risky for alignment, helper calls, and target support for 128-bit operations.

## Test/Build Signals

The leading `// Compiler:` and `// Run-time:` comments are the main test contract. Passing signals are successful compilation and the expected runtime status; failures point to ABI, lowering, optimizer, or platform-runner regressions depending on the fixture.
