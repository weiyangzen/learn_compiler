# Research: sources/rust/src/tools/clippy/tests/ui/suspicious_doc_comments_unfixable.rs

## Purpose

This Clippy UI fixture exercises `suspicious_doc_comments` behavior around doc comments that look like they document expressions or statements. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `empty_line_after_doc_comments, and suspicious_doc_comments`.
- Expected diagnostic markers target: `suspicious_doc_comments`.
- Functions and methods used as scenarios include `foo, and main`.
- Harness attributes/directives include `#![allow(unused, clippy::empty_line_after_doc_comments)], #![warn(clippy::suspicious_doc_comments)], and //@no-rustfix`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `suspicious_doc_comments`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `foo, and main`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 5, 13 bind diagnostics to exact statements or item declarations.

## Dependencies

- Direct API families used by the test include standard library (`std`).
- Notable imports/externs: `use std::mem`.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `suspicious_doc_comments` and related lint interactions.
- Rustfix integration signal: explicit `//@no-rustfix` prevents automated fix validation, and filename marks this as an unfixable or non-rustfix fixture.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.

## Test/Build Signals

- Build/test signal: 20 source lines; 2 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `empty_line_after_doc_comments, and suspicious_doc_comments`.
- Expected-failure signal comes from 2 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
- Rustfix signal: explicit `//@no-rustfix` prevents automated fix validation, and filename marks this as an unfixable or non-rustfix fixture.
