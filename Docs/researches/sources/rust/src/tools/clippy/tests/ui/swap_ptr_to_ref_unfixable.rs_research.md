# Research: sources/rust/src/tools/clippy/tests/ui/swap_ptr_to_ref_unfixable.rs

## Purpose

This Clippy UI fixture exercises `swap_ptr_to_ref` behavior around swapping through references derived from raw pointers. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `swap_ptr_to_ref`.
- Expected diagnostic markers target: `swap_ptr_to_ref`.
- Functions and methods used as scenarios include `main`.
- Macros under test include `addr_of_mut_to_ref`.
- Harness attributes/directives include `#![warn(clippy::swap_ptr_to_ref)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `swap_ptr_to_ref`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `main`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 15, 18, 21 bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers unsafe blocks or functions, and local macros so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include `core` APIs, and macro expansion contexts.
- The file mostly relies on the Rust prelude plus fully qualified paths in examples.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `swap_ptr_to_ref` and related lint interactions.
- Rustfix integration signal: filename marks this as an unfixable or non-rustfix fixture.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Unsafe or uninitialized-memory examples are intentionally present; they should be treated as lint stimuli, not copied into production code.
- Macro expansion can obscure source spans, so expected diagnostics may depend on whether the lint reports call-site or definition-site locations.

## Test/Build Signals

- Build/test signal: 23 source lines; 3 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `swap_ptr_to_ref`.
- Expected-failure signal comes from 3 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
- Rustfix signal: filename marks this as an unfixable or non-rustfix fixture.
