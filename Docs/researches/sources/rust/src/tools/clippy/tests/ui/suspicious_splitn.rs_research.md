# Research: sources/rust/src/tools/clippy/tests/ui/suspicious_splitn.rs

## Purpose

This Clippy UI fixture exercises `suspicious_splitn` behavior around splitn/rsplitn usage with suspicious counts or access patterns. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `needless_splitn, and suspicious_splitn`.
- Expected diagnostic markers target: `suspicious_splitn`.
- Functions and methods used as scenarios include `main`.
- Harness attributes/directives include `#![warn(clippy::suspicious_splitn)], and #![allow(clippy::needless_splitn)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `suspicious_splitn`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `main`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 11, 14, 17, 20, 23, 26, 29, 33 and later bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers const contexts so the lint is checked across more than one AST/HIR shape.

## Dependencies

- The file mostly relies on the Rust prelude plus fully qualified paths in examples.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `suspicious_splitn` and related lint interactions.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.

## Test/Build Signals

- Build/test signal: 37 source lines; 9 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `needless_splitn, and suspicious_splitn`.
- Expected-failure signal comes from 9 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
