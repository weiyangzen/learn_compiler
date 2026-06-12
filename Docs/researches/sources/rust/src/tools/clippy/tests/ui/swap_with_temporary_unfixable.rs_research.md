# Research: sources/rust/src/tools/clippy/tests/ui/swap_with_temporary_unfixable.rs

## Purpose

This Clippy UI fixture exercises `swap_with_temporary` behavior around manual swapping via temporary variables. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `swap_with_temporary`.
- Expected diagnostic markers are present 8 time(s), mostly validated by adjacent UI stderr rather than a distinct extracted lint token.
- Functions and methods used as scenarios include `func, func_returning_refmut, main, and bug`.
- Macros under test include `mac`.
- Harness attributes/directives include `//@no-rustfix, and #![warn(clippy::swap_with_temporary)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `swap_with_temporary`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `func, func_returning_refmut, main, and bug`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 21, 24, 29, 46, 48, 50, 52, 58 bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers local macros, and string/slice cases so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include standard library (`std`), and macro expansion contexts.
- Notable imports/externs: `use std::mem::swap`.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `swap_with_temporary` and related lint interactions.
- Rustfix integration signal: explicit `//@no-rustfix` prevents automated fix validation, and filename marks this as an unfixable or non-rustfix fixture.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Macro expansion can obscure source spans, so expected diagnostics may depend on whether the lint reports call-site or definition-site locations.

## Test/Build Signals

- Build/test signal: 62 source lines; 8 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `swap_with_temporary`.
- Expected-failure signal comes from 8 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
- Rustfix signal: explicit `//@no-rustfix` prevents automated fix validation, and filename marks this as an unfixable or non-rustfix fixture.
