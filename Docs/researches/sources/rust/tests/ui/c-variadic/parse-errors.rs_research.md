# Research: sources/rust/tests/ui/c-variadic/parse-errors.rs

## Purpose
`sources/rust/tests/ui/c-variadic/parse-errors.rs` is a compile-fail UI test with inline expected diagnostics for C-variadic function parsing, ABI validation, and `VaList` handling. It keeps the scenario compact so changes in compiler checking can be attributed to the specific constructs in this file rather than to broader project behavior. The source comment states: "[e2018]~^ ERROR missing pattern for `...` argument"

## Important APIs/Data Structures
- Local functions and entry points: `f`.
- Local data structures and aliases: `A`.
- ABI strings exercised in declarations or function items: `C`.
- Inline diagnostic annotations (`//~`) are part of the test contract and bind errors, warnings, helps, or notes to nearby spans.

## Control Flow
The test is organized as item-level functions (`f`) that the UI harness type-checks even when no runtime entry point is needed. Declarations and calls cover variadic signatures across free functions, extern blocks, inherent impls, and trait methods; the parser/type checker validates each ABI-specific case before codegen. Expected diagnostics include 2 distinct annotated message pattern(s), so diagnostic wording and span placement are part of the observable flow.

## Dependencies
ABIs under test: `C`; crate attributes: `#![crate_type = "lib"]`, `#![deny(varargs_without_pattern)]`.

## Integration Points
Rust compiletest consumes the `//@` directives and inline `//~` annotations to decide whether this file is a run-pass, check-pass, build-pass, or diagnostic UI test. The file targets parsing of `...`, the `c_variadic` feature gate, ABI support tables, `VaList` language item handling, and target-specific calling convention validation. Directives present here: `check-fail`, `run-rustfix`, `revisions: e2015 e2018`, `[e2015] edition: 2015`, `[e2018] edition: 2018`. Revision-specific expectations are encoded for `e2015 e2018`.

## Risks
- Inline diagnostics can become stale when compiler wording, primary spans, or suggestion labels change even if the semantic behavior is still correct.
- C-variadic coverage is target-ABI sensitive; adding or removing ABI support must update both semantic expectations and diagnostics.

## Test/Build Signals
- Compiletest mode/directives: `run-rustfix`.
- Expected diagnostic patterns: `missing pattern for `...` argument`, `this was previously accepted by the compiler`.
- Revisions: `e2015 e2018`.
