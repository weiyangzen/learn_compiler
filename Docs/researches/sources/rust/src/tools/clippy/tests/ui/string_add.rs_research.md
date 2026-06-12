# Research: sources/rust/src/tools/clippy/tests/ui/string_add.rs

## Purpose

This Clippy UI fixture exercises `string_add` behavior around String addition patterns. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `assign_op_pattern, string_add, and string_add_assign`.
- Expected diagnostic markers target: `string_add`.
- Functions and methods used as scenarios include `main`.
- Harness attributes/directives include `//@aux-build:proc_macros.rs`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `string_add`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `main`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 14, 19 bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers string/slice cases so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include macro expansion contexts.
- Notable imports/externs: `extern crate proc_macros, and use proc_macros::external`.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `string_add` and related lint interactions.
- Revision or target directives affect how the harness invokes rustc: `//@aux-build:proc_macros.rs`.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Revision, edition, or target directives can produce multiple baselines; updating the fixture requires checking each configured run.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.

## Test/Build Signals

- Build/test signal: 31 source lines; 2 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `assign_op_pattern, string_add, and string_add_assign`.
- Expected-failure signal comes from 2 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
