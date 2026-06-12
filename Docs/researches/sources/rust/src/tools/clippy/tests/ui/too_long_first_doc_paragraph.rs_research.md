# Research: sources/rust/src/tools/clippy/tests/ui/too_long_first_doc_paragraph.rs

## Purpose

This Clippy UI fixture exercises `too_long_first_doc_paragraph` behavior around overlong first paragraphs in documentation comments. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `too_long_first_doc_paragraph`.
- Expected diagnostic markers target: `too_long_first_doc_paragraph`.
- Local data structures/types include `Bar, Enum, Union, and Union2`.
- Functions and methods used as scenarios include `f, issue_14274, and main`.
- Impl blocks exercise `Bar`.
- Harness attributes/directives include `//@no-rustfix, and #![warn(clippy::too_long_first_doc_paragraph)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `too_long_first_doc_paragraph`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `f, issue_14274, and main`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 9, 17, 39, 66 bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers trait or impl resolution so the lint is checked across more than one AST/HIR shape.

## Dependencies

- The file mostly relies on the Rust prelude plus fully qualified paths in examples.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `too_long_first_doc_paragraph` and related lint interactions.
- Rustfix integration signal: explicit `//@no-rustfix` prevents automated fix validation.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- The file contains negative or regression cases, so broadening lint detection may be a regression even if it adds more warnings.

## Test/Build Signals

- Build/test signal: 73 source lines; 4 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `too_long_first_doc_paragraph`.
- Expected-failure signal comes from 4 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
- Rustfix signal: explicit `//@no-rustfix` prevents automated fix validation.
