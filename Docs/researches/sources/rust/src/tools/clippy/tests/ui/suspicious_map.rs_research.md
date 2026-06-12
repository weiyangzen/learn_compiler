# Research: sources/rust/src/tools/clippy/tests/ui/suspicious_map.rs

## Purpose

This Clippy UI fixture exercises `suspicious_map` behavior around Iterator::map results ignored by following operations. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `map_with_unused_argument_over_ranges, and suspicious_map`.
- Expected diagnostic markers target: `suspicious_map`.
- Functions and methods used as scenarios include `main, negative, and do_something`.
- Harness attributes/directives include `#![allow(clippy::map_with_unused_argument_over_ranges)], and #![warn(clippy::suspicious_map)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `suspicious_map`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `main, negative, and do_something`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 6, 10 bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers generic parameters and lifetime cases, and string/slice cases so the lint is checked across more than one AST/HIR shape.

## Dependencies

- The file mostly relies on the Rust prelude plus fully qualified paths in examples.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `suspicious_map` and related lint interactions.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.

## Test/Build Signals

- Build/test signal: 35 source lines; 2 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `map_with_unused_argument_over_ranges, and suspicious_map`.
- Expected-failure signal comes from 2 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
- Runtime execution is not the purpose; placeholder panics such as `unimplemented!` are acceptable because compile-time linting is the checked behavior.
