# Research: sources/rust/src/tools/clippy/tests/ui/uninhabited_references.rs

## Purpose

This Clippy UI fixture exercises `uninhabited_references` behavior around references to uninhabited types. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `missing_transmute_annotations, and uninhabited_references`.
- Expected diagnostic markers target: `uninhabited_references`.
- Functions and methods used as scenarios include `ret_uninh_ref, and main`.
- Macros under test include `ret_something`.
- Harness attributes/directives include `#![warn(clippy::uninhabited_references)], #![allow(clippy::missing_transmute_annotations)], and #![feature(never_type)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `uninhabited_references`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `ret_uninh_ref, and main`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 6, 13, 15, 26 bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers unsafe blocks or functions, local macros, and transmute calls so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include standard library (`std`), and macro expansion contexts.
- The file mostly relies on the Rust prelude plus fully qualified paths in examples.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `uninhabited_references` and related lint interactions.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Unsafe or uninitialized-memory examples are intentionally present; they should be treated as lint stimuli, not copied into production code.
- Macro expansion can obscure source spans, so expected diagnostics may depend on whether the lint reports call-site or definition-site locations.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.

## Test/Build Signals

- Build/test signal: 27 source lines; 4 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `missing_transmute_annotations, and uninhabited_references`.
- Expected-failure signal comes from 4 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
