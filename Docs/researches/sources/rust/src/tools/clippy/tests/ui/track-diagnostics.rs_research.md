# Research: sources/rust/src/tools/clippy/tests/ui/track-diagnostics.rs

## Purpose

This Clippy UI fixture exercises `track-diagnostics` behavior around track-diagnostics. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Expected diagnostic markers are present 2 time(s), mostly validated by adjacent UI stderr rather than a distinct extracted lint token.
- Local data structures/types include `A, and B`.
- Functions and methods used as scenarios include `main`.
- Harness attributes/directives include `//@compile-flags: -Z track-diagnostics, //@normalize-stderr-test: ".rs:\d+:\d+" -> ".rs:LL:CC", and //@normalize-stderr-test: "/rustc-dev/[0-9a-f]+/" -> ""`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `track-diagnostics`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `main`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 11, 12 bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers const contexts so the lint is checked across more than one AST/HIR shape.

## Dependencies

- The file mostly relies on the Rust prelude plus fully qualified paths in examples.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `track-diagnostics` and related lint interactions.
- Revision or target directives affect how the harness invokes rustc: `//@compile-flags: -Z track-diagnostics`.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Revision, edition, or target directives can produce multiple baselines; updating the fixture requires checking each configured run.

## Test/Build Signals

- Build/test signal: 14 source lines; 2 expected diagnostic marker(s) in the listed source file.
- Expected-failure signal comes from 2 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
