# Research: sources/rust/tests/rustdoc-ui/issues/ice-macro-hidden-exported-macro-defid-101076.rs

## Purpose
This source is a rustdoc regression coverage for a tracked issue test focused on ice macro hidden exported macro defid 101076. The success condition is that rustdoc or rustc accepts the crate without unexpected diagnostics. The scenario is regression-oriented and primarily guards against internal compiler errors.
Key local themes: `rustdoc`.

## Important APIs and Data Structures
Primary declared Rust items are `macro_rules! first_macro`, `mod foo`, `macro_rules! second_macro`.
Attributes shape the test surface: `#[macro_export`.
Representative first code token: `const _: () = {`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`macro_rules! first_macro`, `mod foo`, `macro_rules! second_macro`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc UI testing, compiletest directive parsing, and stderr/stdout golden files.

## Risks
The main risk is accidental broadening or weakening of the regression so it no longer covers the intended rustdoc path.

## Test and Build Signals
Compiletest/rustdoc directives include `check-pass`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#[macro_export`. The file has 15 lines, giving a compact UI-test surface for golden-output review.
