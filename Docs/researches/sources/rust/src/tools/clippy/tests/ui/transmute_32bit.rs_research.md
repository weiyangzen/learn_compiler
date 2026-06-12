# Research: sources/rust/src/tools/clippy/tests/ui/transmute_32bit.rs

## Purpose

This Clippy UI fixture exercises `transmute` behavior around unsafe transmute patterns that have clearer or safer forms. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `wrong_transmute`.
- Expected diagnostic markers target: `wrong_transmute`.
- Functions and methods used as scenarios include `main`.
- Harness attributes/directives include `//@ignore-bitwidth: 64`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `transmute`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `main`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 6, 8, 10, 12 bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers unsafe blocks or functions, const contexts, and transmute calls so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include standard library (`std`).
- The file mostly relies on the Rust prelude plus fully qualified paths in examples.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `transmute` and related lint interactions.
- Revision or target directives affect how the harness invokes rustc: `//@ignore-bitwidth: 64`.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.
- The test also guards interactions with secondary diagnostics `wrong_transmute` so regressions in neighboring lints are visible.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Unsafe or uninitialized-memory examples are intentionally present; they should be treated as lint stimuli, not copied into production code.
- Revision, edition, or target directives can produce multiple baselines; updating the fixture requires checking each configured run.

## Test/Build Signals

- Build/test signal: 14 source lines; 4 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `wrong_transmute`.
- Expected-failure signal comes from 4 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
