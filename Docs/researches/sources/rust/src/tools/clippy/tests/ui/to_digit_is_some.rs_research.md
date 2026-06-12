# Research: sources/rust/src/tools/clippy/tests/ui/to_digit_is_some.rs

## Purpose

This Clippy UI fixture exercises `to_digit_is_some` behavior around to_digit(...).is_some() checks expressible with is_digit. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `msrv, and to_digit_is_some`.
- Expected diagnostic markers target: `to_digit_is_some`.
- Functions and methods used as scenarios include `main, without_const, and with_const`.
- Harness attributes/directives include `#![warn(clippy::to_digit_is_some)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `to_digit_is_some`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `main, without_const, and with_const`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 8, 10, 17, 27 bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers MSRV-gated cases, and const contexts so the lint is checked across more than one AST/HIR shape.

## Dependencies

- The file mostly relies on the Rust prelude plus fully qualified paths in examples.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `to_digit_is_some` and related lint interactions.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.

## Test/Build Signals

- Build/test signal: 28 source lines; 4 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `msrv, and to_digit_is_some`.
- Expected-failure signal comes from 4 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
