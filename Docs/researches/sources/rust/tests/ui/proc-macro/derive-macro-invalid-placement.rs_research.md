# Research: sources/rust/tests/ui/proc-macro/derive-macro-invalid-placement.rs

## Purpose
Rust UI test for procedural macro expansion, token/span handling, attributes, derives, or proc_macro API behavior; expected diagnostics exercise `fn foo<#[derive(Debug)] T>() { //ERROR expected non-...`, `#[derive(Debug)] //ERROR expected non-macro...`, `#[derive(Debug)] //ERROR `derive` may only be...`. The file has 39 line(s) and 1205 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `foo`, `main`
- structs: `Foo`
- crate attributes: `feature(stmt_expr_attributes)`
- item attributes: `derive(Debug)`, `allow(dead_code)`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.
- `main` is the terminal entry point and usually instantiates or calls the tested items so access checks occur outside their defining scope.

## Dependencies
- No explicit `extern crate`, `use`, `aux-build`, or compile flag dependencies were detected inside this listed file.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.
- Feature-gated behavior depends on nightly compiler gates and may change with stabilization or gate renaming.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `fn foo<#[derive(Debug)] T>() { //ERROR expected non-macro attribute, found attribute macro`; `#[derive(Debug)] //ERROR expected non-macro attribute, found attribute macro`; `#[derive(Debug)] //ERROR `derive` may only be applied to `struct`s, `enum`s and `union`s`; `ERROR `derive` may only be applied to `struct`s, `enum`s and `union`s`.
