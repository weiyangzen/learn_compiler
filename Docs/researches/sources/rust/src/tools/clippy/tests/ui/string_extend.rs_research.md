# Research: sources/rust/src/tools/clippy/tests/ui/string_extend.rs

## Purpose

This Clippy UI fixture exercises `string_extend` behavior around String::extend usage that can use push_str or push. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Expected diagnostic markers are present 4 time(s), mostly validated by adjacent UI stderr rather than a distinct extracted lint token.
- Local data structures/types include `HasChars`.
- Functions and methods used as scenarios include `chars, and main`.
- Impl blocks exercise `HasChars`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `string_extend`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `chars, and main`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 17, 21, 25, 36 bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers trait or impl resolution, and string/slice cases so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include standard library (`std`).
- The file mostly relies on the Rust prelude plus fully qualified paths in examples.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `string_extend` and related lint interactions.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.

## Test/Build Signals

- Build/test signal: 37 source lines; 4 expected diagnostic marker(s) in the listed source file.
- Expected-failure signal comes from 4 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
