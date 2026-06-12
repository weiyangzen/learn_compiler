# Research: sources/rust/tests/ui/asm/x86_64/naked_asm_escape.rs
## Purpose
This file is a inline assembly x86_64 UI test named `naked asm escape`. It exercises diagnostic output using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `https://github.com/rust-lang/rust/issues/151950`.

## Important APIs/Data Structures
- Functions: `inject`, `inject_`, `print_0`, `print_1`, `main`.
- Inline assembly sites use `asm!` operands, register classes, options, symbols, constants, or ABI clobbers.
- Naked assembly sites use `naked_asm!` inside naked functions.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- Assembly macro invocations force parsing, operand checking, options validation, and target-specific register handling during compilation.
- Annotated failing lines intentionally stop normal compilation with expected diagnostics.

## Dependencies
- Depends on Rust inline/global assembly macros and x86_64 register/ABI validation.

## Integration Points
- Inline `//~` annotations bind compiler diagnostics to exact source spans.
- The file is tied to x86_64 compiletest targeting and assembly parser/type checker coverage.

## Risks
- Assembly or unsafe blocks can hide codegen-sensitive assumptions; changes may pass type checking while altering backend requirements.
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.
- Diagnostic wording and span placement are part of the test contract and can break the UI baseline even when semantics remain correct.

## Test/Build Signals
- Harness directives: `@ build-fail`, `@ only-x86_64-unknown-linux-gnu`, `@ dont-check-compiler-stderr`, `@ dont-check-compiler-stdout`, `@ ignore-backends: gcc`.
- Expected inline diagnostics: 1 marker(s), including `~? ERROR linking`.
- Relevant attributes include `#[unsafe(naked)]`, `#[unsafe(naked)]`.

