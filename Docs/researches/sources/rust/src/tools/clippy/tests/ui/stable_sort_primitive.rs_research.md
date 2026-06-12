# Research: sources/rust/src/tools/clippy/tests/ui/stable_sort_primitive.rs

## Purpose

This Clippy UI fixture exercises `stable_sort_primitive` behavior around stable sorting used for primitive slices where unstable sort is enough. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `stable_sort_primitive, and useless_vec`.
- Expected diagnostic markers target: `stable_sort_primitive`.
- Functions and methods used as scenarios include `main`.
- Harness attributes/directives include `#![warn(clippy::stable_sort_primitive)], and #![allow(clippy::useless_vec)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `stable_sort_primitive`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `main`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 8, 11, 14, 17, 20, 23, 26 bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers Vec allocation or collection cases, and string/slice cases so the lint is checked across more than one AST/HIR shape.

## Dependencies

- The file mostly relies on the Rust prelude plus fully qualified paths in examples.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `stable_sort_primitive` and related lint interactions.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.

## Test/Build Signals

- Build/test signal: 39 source lines; 7 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `stable_sort_primitive, and useless_vec`.
- Expected-failure signal comes from 7 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
