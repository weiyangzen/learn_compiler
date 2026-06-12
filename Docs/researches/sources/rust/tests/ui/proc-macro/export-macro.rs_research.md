# Research: sources/rust/tests/ui/proc-macro/export-macro.rs

## Purpose
Rust UI test for procedural macro expansion, token/span handling, attributes, derives, or proc_macro API behavior; expected diagnostics exercise `macro_rules! foo { //ERROR cannot export...`. The file has 9 line(s) and 203 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- macro_rules: `foo`
- crate attributes: `crate_type = "proc-macro"`
- item attributes: `macro_export`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.

## Dependencies
- No explicit `extern crate`, `use`, `aux-build`, or compile flag dependencies were detected inside this listed file.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `macro_rules! foo { //ERROR cannot export macro_rules! macros from a `proc-macro` crate...`.
