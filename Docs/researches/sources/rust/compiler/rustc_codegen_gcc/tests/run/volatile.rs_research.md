# Research: sources/rust/compiler/rustc_codegen_gcc/tests/run/volatile.rs

## Purpose

`volatile.rs` is a rustc_codegen_gcc run-test fixture focused on single volatile read behavior on a structured value. It compiles a small Rust program with the GCC backend and then validates behavior by process exit status, assertions, or observable side effects.

## Important APIs/Data Structures

The fixture defines a small `Struct`, casts a pointer, and uses `read_volatile` to obtain the value.

## Control Flow

`main` performs the volatile read and checks the loaded fields against expected data.

## Dependencies

The fixture is driven by the GCC backend `lang_tester` harness, normally with `mini_core` for no-std style tests or with `std` for host-only checks. It depends on standard volatile pointer APIs and backend load flags.

## Integration Points

The file integrates through `tests/run`, where it is compiled in debug and release modes by the harness. For cross targets, the same executable path can be copied into the configured VM/chroot runner.

## Risks

Volatile operations must not be removed, merged, or treated as ordinary loads; aggregate volatile loads also require correct type lowering.

## Test/Build Signals

The leading `// Compiler:` and `// Run-time:` comments are the main test contract. Passing signals are successful compilation and the expected runtime status; failures point to ABI, lowering, optimizer, or platform-runner regressions depending on the fixture.
