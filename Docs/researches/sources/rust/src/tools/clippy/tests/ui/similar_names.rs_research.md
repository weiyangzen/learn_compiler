# Research: sources/rust/src/tools/clippy/tests/ui/similar_names.rs

## Purpose

This Clippy UI fixture exercises `similar_names` behavior around nearby identifiers with confusingly similar names. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `diverging_sub_expression, empty_loop, let_unit_value, never_loop, println_empty_string, and similar_names`.
- Expected diagnostic markers target: `similar_names`.
- Local data structures/types include `Foo`.
- Functions and methods used as scenarios include `main, foo, and ignore_underscore_prefix`.
- Harness attributes/directives include `#![warn(clippy::similar_names)], and #![allow(`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `similar_names`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `main, foo, and ignore_underscore_prefix`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 48, 52, 57, 79, 84, 113 bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers panic/test attribute behavior, and pattern matching control flow so the lint is checked across more than one AST/HIR shape.

## Dependencies

- The file mostly relies on the Rust prelude plus fully qualified paths in examples.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `similar_names` and related lint interactions.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.
- The file contains negative or regression cases, so broadening lint detection may be a regression even if it adds more warnings.

## Test/Build Signals

- Build/test signal: 140 source lines; 6 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `diverging_sub_expression, empty_loop, let_unit_value, never_loop, println_empty_string, and similar_names`.
- Expected-failure signal comes from 6 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
- Runtime execution is not the purpose; placeholder panics such as `unimplemented!` are acceptable because compile-time linting is the checked behavior.
