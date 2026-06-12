# Research: sources/rust/tests/ui/asm/x86_64/multiple-clobber-abi.rs
## Purpose
This file is a inline assembly x86_64 UI test named `multiple clobber abi`. It exercises successful compilation/execution using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `Checks that multiple clobber_abi options can be used`; `call `foo` with `x` as the input, and then `bar` with the output of `foo``; `and output that to `y``.

## Important APIs/Data Structures
- Functions: `foo`, `bar`, `main`.
- Inline assembly sites use `asm!` operands, register classes, options, symbols, constants, or ABI clobbers.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- Assembly macro invocations force parsing, operand checking, options validation, and target-specific register handling during compilation.

## Dependencies
- Imports local or standard items through `use` statements: `std::arch::asm`.
- Depends on Rust inline/global assembly macros and x86_64 register/ABI validation.

## Integration Points
- The source participates in run-pass execution after compilation.
- The file is tied to x86_64 compiletest targeting and assembly parser/type checker coverage.

## Risks
- Assembly or unsafe blocks can hide codegen-sensitive assumptions; changes may pass type checking while altering backend requirements.

## Test/Build Signals
- Harness directives: `@ run-pass`, `@ needs-asm-support`, `@ only-x86_64`.
- No inline error markers; pass/fail is determined by successful compilation or execution.

