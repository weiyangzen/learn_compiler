# Research: sources/rust/src/tools/clippy/tests/ui/transmutes_expressible_as_ptr_casts.rs

## Purpose

This Clippy UI fixture exercises `transmutes_expressible_as_ptr_casts` behavior around transmutes that can be pointer casts. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `borrow_as_ptr, missing_transmute_annotations, transmute_ptr_to_ptr, transmutes_expressible_as_ptr_casts, and useless_transmute`.
- Expected diagnostic markers target: `transmute_ptr_to_ptr, transmutes_expressible_as_ptr_casts, and useless_transmute`.
- Local data structures/types include `Single, and Pair`.
- Functions and methods used as scenarios include `main, foo, trigger_do_check_to_emit_error, cannot_be_expressed_as_pointer_cast, issue_10449, f, and issue_12402`.
- Harness attributes/directives include `#![warn(clippy::transmutes_expressible_as_ptr_casts)], #![warn(clippy::useless_transmute)], #![warn(clippy::transmute_ptr_to_ptr)], #![allow(unused, clippy::borrow_as_ptr, clippy::missing_transmute_annotations)], and #![allow(function_casts_as_integer)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `transmutes_expressible_as_ptr_casts`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `main, foo, trigger_do_check_to_emit_error, cannot_be_expressed_as_pointer_cast, issue_10449, and f`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 21, 28, 35, 42, 51, 56, 60, 72 and later bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers unsafe blocks or functions, const contexts, generic parameters and lifetime cases, and transmute calls so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include standard library (`std`).
- Notable imports/externs: `use std::mem::{size_of, transmute}`.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `transmutes_expressible_as_ptr_casts` and related lint interactions.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.
- The test also guards interactions with secondary diagnostics `transmute_ptr_to_ptr, and useless_transmute` so regressions in neighboring lints are visible.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Unsafe or uninitialized-memory examples are intentionally present; they should be treated as lint stimuli, not copied into production code.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.

## Test/Build Signals

- Build/test signal: 105 source lines; 9 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `borrow_as_ptr, missing_transmute_annotations, transmute_ptr_to_ptr, transmutes_expressible_as_ptr_casts, and useless_transmute`.
- Expected-failure signal comes from 9 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
