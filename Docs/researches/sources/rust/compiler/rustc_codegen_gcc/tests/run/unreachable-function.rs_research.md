# Research: sources/rust/compiler/rustc_codegen_gcc/tests/run/unreachable-function.rs

## Purpose

`unreachable-function.rs` is a rustc_codegen_gcc run-test fixture focused on calls to functions that should be unreachable or diverging. It compiles a small Rust program with the GCC backend and then validates behavior by process exit status, assertions, or observable side effects.

## Important APIs/Data Structures

The fixture defines a function whose body or call path reaches unreachable behavior and a `main` that validates control flow.

## Control Flow

`main` executes the selected path; correct lowering should preserve the expected process status or return behavior.

## Dependencies

The fixture is driven by the GCC backend `lang_tester` harness, normally with `mini_core` for no-std style tests or with `std` for host-only checks. It depends on `mini_core` unreachable/abort-like semantics if used in the file.

## Integration Points

The file integrates through `tests/run`, where it is compiled in debug and release modes by the harness. For cross targets, the same executable path can be copied into the configured VM/chroot runner.

## Risks

The risk is generating fallthrough code after unreachable terminators or optimizing away required control-flow edges incorrectly.

## Test/Build Signals

The leading `// Compiler:` and `// Run-time:` comments are the main test contract. Passing signals are successful compilation and the expected runtime status; failures point to ABI, lowering, optimizer, or platform-runner regressions depending on the fixture.
