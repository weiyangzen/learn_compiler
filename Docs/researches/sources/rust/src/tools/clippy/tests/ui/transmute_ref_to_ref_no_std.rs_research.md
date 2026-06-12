# Research: sources/rust/src/tools/clippy/tests/ui/transmute_ref_to_ref_no_std.rs

## Purpose

This Clippy UI fixture exercises `transmute_ptr_to_ptr` behavior around pointer-to-pointer transmutes expressible as casts. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `cast_slice_different_sizes, missing_transmute_annotations, and transmute_ptr_to_ptr`.
- Expected diagnostic markers target: `transmute_ptr_to_ptr`.
- Functions and methods used as scenarios include `panic, and main`.
- Harness attributes/directives include `#![deny(clippy::transmute_ptr_to_ptr)], #![allow(dead_code, clippy::missing_transmute_annotations, clippy::cast_slice_different_sizes)], #![feature(lang_items)], and #![no_std]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `transmute_ptr_to_ptr`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `panic, and main`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 20, 24, 28 bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers unsafe blocks or functions, panic/test attribute behavior, and transmute calls so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include `core` APIs.
- Notable imports/externs: `use core::panic::PanicInfo`.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `transmute_ptr_to_ptr` and related lint interactions.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Unsafe or uninitialized-memory examples are intentionally present; they should be treated as lint stimuli, not copied into production code.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.

## Test/Build Signals

- Build/test signal: 30 source lines; 3 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `cast_slice_different_sizes, missing_transmute_annotations, and transmute_ptr_to_ptr`.
- Expected-failure signal comes from 3 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
