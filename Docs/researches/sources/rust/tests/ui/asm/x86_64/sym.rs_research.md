# Research: sources/rust/tests/ui/asm/x86_64/sym.rs
## Purpose
This file is a inline assembly x86_64 UI test named `sym`. It exercises successful compilation/execution using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `The compiler will generate a shim to hide the caller location parameter.`.

## Important APIs/Data Structures
- Functions: `f1`, `f2`, `main`.
- Constants: `u32`, `u32`, `u32`, `u32`, `u32`, `u32`.
- Statics: `S1`, `S2`.
- Macros: `call`, `static_addr`, `static_tls_addr`.
- Inline assembly sites use `asm!` operands, register classes, options, symbols, constants, or ABI clobbers.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- Assembly macro invocations force parsing, operand checking, options validation, and target-specific register handling during compilation.

## Dependencies
- Imports local or standard items through `use` statements: `std::arch::asm`.
- Requires unstable feature gates: `thread_local`.
- Depends on Rust inline/global assembly macros and x86_64 register/ABI validation.

## Integration Points
- The source participates in run-pass execution after compilation.
- The file is tied to x86_64 compiletest targeting and assembly parser/type checker coverage.

## Risks
- Assembly or unsafe blocks can hide codegen-sensitive assumptions; changes may pass type checking while altering backend requirements.
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.
- Unstable feature gates mean the test may need updates when feature names, gates, or diagnostics evolve.

## Test/Build Signals
- Harness directives: `@ only-x86_64`, `@ only-linux`, `@ needs-asm-support`, `@ run-pass`.
- No inline error markers; pass/fail is determined by successful compilation or execution.
- Relevant attributes include `#[track_caller]`.

