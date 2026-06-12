# Research: sources/rust/tests/ui/asm/x86_64/target-feature-attr.rs
## Purpose
This file is a inline assembly x86_64 UI test named `target feature attr`. It exercises diagnostic output using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `Set the base cpu explicitly, in case the default has been changed.`.

## Important APIs/Data Structures
- Functions: `foo`, `bar`, `baz`, `baz2`, `main`.
- Inline assembly sites use `asm!` operands, register classes, options, symbols, constants, or ABI clobbers.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- Assembly macro invocations force parsing, operand checking, options validation, and target-specific register handling during compilation.
- Annotated failing lines intentionally stop normal compilation with expected diagnostics.

## Dependencies
- External crates declared in the source: `minicore`.
- Imports local or standard items through `use` statements: `minicore::*`.
- Requires unstable feature gates: `no_core`.
- Depends on Rust inline/global assembly macros and x86_64 register/ABI validation.

## Integration Points
- The test integrates with separately compiled auxiliary crates through `extern crate`.
- Inline `//~` annotations bind compiler diagnostics to exact source spans.
- The file is tied to x86_64 compiletest targeting and assembly parser/type checker coverage.

## Risks
- Assembly or unsafe blocks can hide codegen-sensitive assumptions; changes may pass type checking while altering backend requirements.
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.
- Diagnostic wording and span placement are part of the test contract and can break the UI baseline even when semantics remain correct.
- Unstable feature gates mean the test may need updates when feature names, gates, or diagnostics evolve.

## Test/Build Signals
- Harness directives: `@ add-minicore`, `@ compile-flags: --target x86_64-unknown-linux-gnu -C target-cpu=x86-64`, `@ needs-llvm-components: x86`.
- Expected inline diagnostics: 4 marker(s), including `~^ ERROR: register class `ymm_reg` requires the `avx` target feature`, `~| ERROR: register class `ymm_reg` requires the `avx` target feature`, `~| ERROR: register class `ymm_reg` requires the `avx` target feature`, `~^ ERROR: register class `kreg` requires at least one of the following target features: avx512bw, avx512f`.
- Relevant attributes include `#[target_feature(enable = "avx")]`, `#[target_feature(enable = "avx512bw")]`.

