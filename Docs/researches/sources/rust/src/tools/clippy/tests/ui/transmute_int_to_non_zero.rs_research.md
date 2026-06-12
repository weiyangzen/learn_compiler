# Research: sources/rust/src/tools/clippy/tests/ui/transmute_int_to_non_zero.rs

## Purpose

This Clippy UI fixture exercises `transmute_int_to_non_zero` behavior around integer-to-NonZero transmutes. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `missing_transmute_annotations, and transmute_int_to_non_zero`.
- Expected diagnostic markers target: `transmute_int_to_non_zero`.
- Functions and methods used as scenarios include `main`.
- Harness attributes/directives include `#![warn(clippy::transmute_int_to_non_zero)], and #![allow(clippy::missing_transmute_annotations)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `transmute_int_to_non_zero`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `main`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 20, 23, 26, 29, 32, 35, 38, 41 and later bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers unsafe blocks or functions, and transmute calls so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include standard library (`std`), and `core` APIs.
- Notable imports/externs: `use core::num::NonZero`.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `transmute_int_to_non_zero` and related lint interactions.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Unsafe or uninitialized-memory examples are intentionally present; they should be treated as lint stimuli, not copied into production code.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.

## Test/Build Signals

- Build/test signal: 60 source lines; 10 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `missing_transmute_annotations, and transmute_int_to_non_zero`.
- Expected-failure signal comes from 10 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
