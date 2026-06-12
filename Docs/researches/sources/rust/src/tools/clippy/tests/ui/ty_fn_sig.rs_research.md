# Research: sources/rust/src/tools/clippy/tests/ui/ty_fn_sig.rs

## Purpose

This Clippy UI fixture exercises `ty_fn_sig` behavior around type aliases for function signatures. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- No inline `//~` diagnostic markers were detected; this fixture is primarily a compile/pass or stderr-baseline case.
- Functions and methods used as scenarios include `retry, and main`.
- Harness attributes/directives include `//@ check-pass`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `ty_fn_sig`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `retry, and main`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- The fixture deliberately covers generic parameters and lifetime cases so the lint is checked across more than one AST/HIR shape.

## Dependencies

- The file mostly relies on the Rust prelude plus fully qualified paths in examples.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `ty_fn_sig` and related lint interactions.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- With few or no inline diagnostics, the pass condition may be absence of warnings; adding a new warning can still break the UI test.

## Test/Build Signals

- Build/test signal: 15 source lines; 0 expected diagnostic marker(s) in the listed source file.
- Expected-pass signal is the absence of inline diagnostic markers for the target code paths.
