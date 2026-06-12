# Research: sources/rust/tests/ui/coherence/deep-bad-copy-reason.rs

## Purpose
This Rust UI test covers copy-like trait implementation legality and diagnostics. It is a diagnostic regression fixture centered on `clone`, `assert_is_copy`, `main`, `ListS`, `Interned`, `List` and expects diagnostics such as `cannot be known at compilation time`, `the trait `Copy` cannot be implemented for this type`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `clone`, `assert_is_copy`, `main`.
- Local types, traits, aliases, or unions: `ListS`, `Interned`, `List`, `OpaqueListContents`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `Clone for Interned<'a, T>`, `Copy for Interned<'a, T>`, `Clone for List<'tcx, T>`, `Copy for List<'tcx, T>`.

## Control Flow
The file is mostly declarative: traits, types, and impl blocks create obligations, overlap candidates, or signature comparisons. Coherence and trait checking run over those declarations before `main` does anything meaningful.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; expected diagnostic annotations in `//~` comments; nightly feature gates: extern_types; rustc trait solving, coherence, orphan-check, and diagnostics machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for `cannot be known at compilation time`, `the trait `Copy` cannot be implemented for this type`.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates; trait solver or orphan-rule changes may make impls overlap, stop overlapping, or report different primary obligations.

## Test/Build Signals
Compiletest directives: none; the default UI compile mode applies. Feature gates: `extern_types`. Expected errors: 2 unique diagnostic tokens, including `cannot be known at compilation time`, `the trait `Copy` cannot be implemented for this type`.
