# Research: sources/rust/tests/ui/asm/x86_64/type-check-2.rs
## Purpose
This file is a inline assembly x86_64 UI test named `type check 2`. It exercises diagnostic output using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `Inputs must be initialized`; `Outputs require mutable places`; `Register operands must be Copy`; `Register operands must be integers, floats, SIMD vectors, pointers or`.

## Important APIs/Data Structures
- ADTs: `SimdNonCopy`.
- Functions: `test1`, `test2`, `main`.
- Associated/type aliases: `asm`, `let`.
- Constants: `u8`.
- Inline assembly sites use `asm!` operands, register classes, options, symbols, constants, or ABI clobbers.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- Assembly macro invocations force parsing, operand checking, options validation, and target-specific register handling during compilation.
- Annotated failing lines intentionally stop normal compilation with expected diagnostics.

## Dependencies
- Imports local or standard items through `use` statements: `std::arch::{asm, global_asm}`.
- Requires unstable feature gates: `repr_simd`, `never_type`.
- Depends on Rust inline/global assembly macros and x86_64 register/ABI validation.

## Integration Points
- Inline `//~` annotations bind compiler diagnostics to exact source spans.
- The file is tied to x86_64 compiletest targeting and assembly parser/type checker coverage.

## Risks
- Assembly or unsafe blocks can hide codegen-sensitive assumptions; changes may pass type checking while altering backend requirements.
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.
- Diagnostic wording and span placement are part of the test contract and can break the UI baseline even when semantics remain correct.
- Unstable feature gates mean the test may need updates when feature names, gates, or diagnostics evolve.

## Test/Build Signals
- Harness directives: `@ only-x86_64`.
- Expected inline diagnostics: 10 marker(s), including `~^ ERROR isn't initialized`, `~^ ERROR isn't initialized`, `~^ ERROR is not declared as mutable`, `~^ ERROR arguments for inline assembly must be copyable`, `~^ ERROR cannot use value of type`, `~^ ERROR cannot use value of type `Vec<i32>` for inline assembly` and 4 more.
- Relevant attributes include `#[repr(simd)]`.

