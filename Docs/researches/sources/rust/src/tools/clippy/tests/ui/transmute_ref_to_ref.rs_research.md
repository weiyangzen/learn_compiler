# Research: sources/rust/src/tools/clippy/tests/ui/transmute_ref_to_ref.rs

## Purpose

This Clippy UI fixture exercises `transmute_ref_to_ref` behavior around reference-to-reference transmutes. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `cast_slice_different_sizes, missing_transmute_annotations, and transmute_ptr_to_ptr`.
- Expected diagnostic markers target: `transmute_ptr_to_ptr`.
- Functions and methods used as scenarios include `main, and issue16104`.
- Macros under test include `call, and take_ref`.
- Harness attributes/directives include `#![deny(clippy::transmute_ptr_to_ptr)], and #![allow(dead_code, clippy::missing_transmute_annotations, clippy::cast_slice_different_sizes)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `transmute_ref_to_ref`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `main, and issue16104`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 8, 12, 16, 34, 36 bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers unsafe blocks or functions, local macros, const contexts, and transmute calls so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include standard library (`std`), and macro expansion contexts.
- The file mostly relies on the Rust prelude plus fully qualified paths in examples.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `transmute_ref_to_ref` and related lint interactions.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.
- The test also guards interactions with secondary diagnostics `transmute_ptr_to_ptr` so regressions in neighboring lints are visible.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Unsafe or uninitialized-memory examples are intentionally present; they should be treated as lint stimuli, not copied into production code.
- Macro expansion can obscure source spans, so expected diagnostics may depend on whether the lint reports call-site or definition-site locations.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.

## Test/Build Signals

- Build/test signal: 38 source lines; 5 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `cast_slice_different_sizes, missing_transmute_annotations, and transmute_ptr_to_ptr`.
- Expected-failure signal comes from 5 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
