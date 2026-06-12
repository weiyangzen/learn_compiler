# Research: sources/rust/tests/ui/asm/x86_64/type-check-3.rs
## Purpose
This file is a inline assembly x86_64 UI test named `type check 3`. It exercises diagnostic output using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `Types must be listed in the register class.`; `Template modifier suggestions for sub-registers`.

## Important APIs/Data Structures
- Functions: `main`.
- Associated/type aliases: `asm`.
- Inline assembly sites use `asm!` operands, register classes, options, symbols, constants, or ABI clobbers.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- Assembly macro invocations force parsing, operand checking, options validation, and target-specific register handling during compilation.
- Annotated failing lines intentionally stop normal compilation with expected diagnostics.

## Dependencies
- Imports local or standard items through `use` statements: `std::arch::{asm, global_asm}`, `std::arch::x86_64::{_mm256_setzero_ps, _mm_setzero_ps}`.
- Depends on Rust inline/global assembly macros and x86_64 register/ABI validation.

## Integration Points
- Inline `//~` annotations bind compiler diagnostics to exact source spans.
- The file is tied to x86_64 compiletest targeting and assembly parser/type checker coverage.

## Risks
- Assembly or unsafe blocks can hide codegen-sensitive assumptions; changes may pass type checking while altering backend requirements.
- Diagnostic wording and span placement are part of the test contract and can break the UI baseline even when semantics remain correct.

## Test/Build Signals
- Harness directives: `@ only-x86_64`, `@ compile-flags: -C target-feature=+avx512f`.
- Expected inline diagnostics: 13 marker(s), including `~^ ERROR type `i128` cannot be used with this register class`, `~^ ERROR type `__m128` cannot be used with this register class`, `~^ ERROR type `__m256` cannot be used with this register class`, `~^ ERROR type `u8` cannot be used with this register class`, `~^ ERROR `avx512bw` target feature is not enabled`, `~^ WARN formatting may not be suitable for sub-register argument` and 7 more.

