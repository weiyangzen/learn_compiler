# Research: sources/rust/src/tools/clippy/tests/ui/unicode.rs

## Purpose

This Clippy UI fixture exercises `unicode` behavior around Unicode identifier and text edge cases. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `invisible_characters, non_ascii_literal, and unicode_not_nfc`.
- Expected diagnostic markers target: `invisible_characters, non_ascii_literal, and unicode_not_nfc`.
- Functions and methods used as scenarios include `zero, canon, uni, single_quote, issue_7739, allowed, denied, and main`.
- Harness attributes/directives include `#![allow(dead_code)], and #![deny(clippy::non_ascii_literal)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `unicode`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `zero, canon, uni, single_quote, issue_7739, and allowed`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 6, 9, 12, 19, 28, 35, 37, 58 bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers const contexts so the lint is checked across more than one AST/HIR shape.

## Dependencies

- The file mostly relies on the Rust prelude plus fully qualified paths in examples.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `unicode` and related lint interactions.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.
- The test also guards interactions with secondary diagnostics `invisible_characters, non_ascii_literal, and unicode_not_nfc` so regressions in neighboring lints are visible.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.

## Test/Build Signals

- Build/test signal: 63 source lines; 8 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `invisible_characters, non_ascii_literal, and unicode_not_nfc`.
- Expected-failure signal comes from 8 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
