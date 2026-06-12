# Research: sources/rust/src/tools/clippy/tests/ui/slow_vector_initialization.rs

## Purpose

This Clippy UI fixture exercises `slow_vector_initialization` behavior around slow Vec zero-initialization patterns. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `manual_repeat_n, and useless_vec`.
- Expected diagnostic markers target: `slow_vector_initialization`.
- Functions and methods used as scenarios include `main, extend_vector, mixed_extend_resize_vector, resize_vector, from_empty_vec, do_stuff, and extend_vector_with_manipulations_between`.
- Macros under test include `x`.
- Harness attributes/directives include `#![allow(clippy::useless_vec, clippy::manual_repeat_n)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `slow_vector_initialization`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `main, extend_vector, mixed_extend_resize_vector, resize_vector, from_empty_vec, and do_stuff`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 11, 17, 26, 38, 43, 52, 62, 67 and later bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers local macros, Vec allocation or collection cases, and pattern matching control flow so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include standard library (`std`), and macro expansion contexts.
- Notable imports/externs: `use std::iter::repeat`.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `slow_vector_initialization` and related lint interactions.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Macro expansion can obscure source spans, so expected diagnostics may depend on whether the lint reports call-site or definition-site locations.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.
- The file contains negative or regression cases, so broadening lint detection may be a regression even if it adds more warnings.

## Test/Build Signals

- Build/test signal: 121 source lines; 13 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `manual_repeat_n, and useless_vec`.
- Expected-failure signal comes from 13 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
