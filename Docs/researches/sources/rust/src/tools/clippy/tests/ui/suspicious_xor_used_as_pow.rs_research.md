# Research: sources/rust/src/tools/clippy/tests/ui/suspicious_xor_used_as_pow.rs

## Purpose

This Clippy UI fixture exercises `suspicious_xor_used_as_pow` behavior around caret used where exponentiation may have been intended. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `eq_op, and suspicious_xor_used_as_pow`.
- Expected diagnostic markers target: `suspicious_xor_used_as_pow`.
- Functions and methods used as scenarios include `main`.
- Macros under test include `macro_test, and macro_test_inside`.
- Harness attributes/directives include `#![allow(unused)], #![warn(clippy::suspicious_xor_used_as_pow)], #![allow(clippy::eq_op)], and //@no-rustfix`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `suspicious_xor_used_as_pow`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `main`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 15, 22, 25, 28, 31, 34, 37 bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers local macros so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include macro expansion contexts.
- The file mostly relies on the Rust prelude plus fully qualified paths in examples.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `suspicious_xor_used_as_pow` and related lint interactions.
- Rustfix integration signal: explicit `//@no-rustfix` prevents automated fix validation.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Macro expansion can obscure source spans, so expected diagnostics may depend on whether the lint reports call-site or definition-site locations.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.
- The file contains negative or regression cases, so broadening lint detection may be a regression even if it adds more warnings.

## Test/Build Signals

- Build/test signal: 48 source lines; 7 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `eq_op, and suspicious_xor_used_as_pow`.
- Expected-failure signal comes from 7 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
- Rustfix signal: explicit `//@no-rustfix` prevents automated fix validation.
