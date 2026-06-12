# Research: sources/rust/src/tools/clippy/tests/ui/tests_outside_test_module.rs

## Purpose

This Clippy UI fixture exercises `tests_outside_test_module` behavior around test functions outside cfg(test) modules. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `tests_outside_test_module`.
- Expected diagnostic markers are present 2 time(s), mostly validated by adjacent UI stderr rather than a distinct extracted lint token.
- Functions and methods used as scenarios include `main, and my_test`.
- Harness attributes/directives include `//@require-annotations-for-level: WARN, #![allow(unused)], and #![warn(clippy::tests_outside_test_module)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `tests_outside_test_module`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `main, and my_test`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 12, 13 bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers configuration or revision-specific cases so the lint is checked across more than one AST/HIR shape.

## Dependencies

- The file mostly relies on the Rust prelude plus fully qualified paths in examples.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `tests_outside_test_module` and related lint interactions.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.
- The file contains negative or regression cases, so broadening lint detection may be a regression even if it adds more warnings.

## Test/Build Signals

- Build/test signal: 20 source lines; 2 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `tests_outside_test_module`.
- Expected-failure signal comes from 2 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
