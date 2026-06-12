# Research: sources/rust/src/tools/clippy/tests/ui/suspicious_doc_comments.rs

## Purpose

This Clippy UI fixture exercises `suspicious_doc_comments` behavior around doc comments that look like they document expressions or statements. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `empty_line_after_doc_comments, and suspicious_doc_comments`.
- Expected diagnostic markers target: `suspicious_doc_comments`.
- Functions and methods used as scenarios include `baz, bar, issue14265, and main`.
- Macros under test include `x`.
- Harness attributes/directives include `#![allow(unused)], #![warn(clippy::suspicious_doc_comments)], and #![allow(clippy::empty_line_after_doc_comments)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `suspicious_doc_comments`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `baz, bar, issue14265, and main`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 7, 12, 26, 40, 49, 58, 65, 78 and later bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers local macros so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include standard library (`std`), and macro expansion contexts.
- Notable imports/externs: `use std::mem`.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `suspicious_doc_comments` and related lint interactions.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Macro expansion can obscure source spans, so expected diagnostics may depend on whether the lint reports call-site or definition-site locations.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.

## Test/Build Signals

- Build/test signal: 94 source lines; 9 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `empty_line_after_doc_comments, and suspicious_doc_comments`.
- Expected-failure signal comes from 9 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
