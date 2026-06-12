# Research: sources/rust/src/tools/clippy/tests/ui/test_attr_in_doctest.rs

## Purpose

This Clippy UI fixture exercises `test_attr_in_doctest` behavior around test attributes embedded in doctest examples. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Expected diagnostic markers target: `test_attr_in_doctest`.
- Functions and methods used as scenarios include `test_attr_in_doctests, and issue16447`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `test_attr_in_doctest`.
- Scenario flow is distributed through `test_attr_in_doctests, and issue16447`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 7, 17 bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers configuration or revision-specific cases, and panic/test attribute behavior so the lint is checked across more than one AST/HIR shape.

## Dependencies

- The file mostly relies on the Rust prelude plus fully qualified paths in examples.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `test_attr_in_doctest` and related lint interactions.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.

## Test/Build Signals

- Build/test signal: 56 source lines; 2 expected diagnostic marker(s) in the listed source file.
- Expected-failure signal comes from 2 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
- Runtime execution is not the purpose; placeholder panics such as `unimplemented!` are acceptable because compile-time linting is the checked behavior.
