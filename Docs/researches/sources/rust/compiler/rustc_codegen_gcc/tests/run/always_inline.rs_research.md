# Research: sources/rust/compiler/rustc_codegen_gcc/tests/run/always_inline.rs

## Purpose

`always_inline.rs` is a rustc_codegen_gcc run-test fixture focused on `#[inline(always)]` propagation through small helper calls. It compiles a small Rust program with the GCC backend and then validates behavior by process exit status, assertions, or observable side effects.

## Important APIs/Data Structures

The file defines several always-inline functions and uses `intrinsics::abort` to flag unexpected results from a C ABI `main`.

## Control Flow

`main` executes the inlined call chain and aborts on mismatch. Successful completion indicates the backend accepted inline attributes and preserved semantics.

## Dependencies

The fixture is driven by the GCC backend `lang_tester` harness, normally with `mini_core` for no-std style tests or with `std` for host-only checks. It depends on `mini_core`, intrinsic abort, and backend attribute lowering.

## Integration Points

The file integrates through `tests/run`, where it is compiled in debug and release modes by the harness. For cross targets, the same executable path can be copied into the configured VM/chroot runner.

## Risks

Inlining is ultimately optimizer-dependent, but the semantic risk is miscompiling functions after applying always-inline attributes or mishandling attributes in declarations.

## Test/Build Signals

The leading `// Compiler:` and `// Run-time:` comments are the main test contract. Passing signals are successful compilation and the expected runtime status; failures point to ABI, lowering, optimizer, or platform-runner regressions depending on the fixture.
