# Research: sources/rust/src/tools/clippy/tests/ui/starts_ends_with.rs

## Purpose

This Clippy UI fixture exercises `starts_ends_with` behavior around prefix/suffix checks expressible with starts_with or ends_with. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `double_ended_iterator_last, needless_ifs, and unnecessary_operation`.
- Expected diagnostic markers are present 16 time(s), mostly validated by adjacent UI stderr rather than a distinct extracted lint token.
- Functions and methods used as scenarios include `main, starts_with, chars_cmp_with_unwrap, and ends_with`.
- Harness attributes/directives include `#![allow(clippy::needless_ifs, dead_code, unused_must_use, clippy::double_ended_iterator_last)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `starts_ends_with`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `main, starts_with, chars_cmp_with_unwrap, and ends_with`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 8, 10, 14, 16, 22, 27, 32, 37 and later bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers string/slice cases so the lint is checked across more than one AST/HIR shape.

## Dependencies

- The file mostly relies on the Rust prelude plus fully qualified paths in examples.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `starts_ends_with` and related lint interactions.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.

## Test/Build Signals

- Build/test signal: 69 source lines; 16 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `double_ended_iterator_last, needless_ifs, and unnecessary_operation`.
- Expected-failure signal comes from 16 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
