# Research: sources/rust/tests/ui/c-variadic/not-dyn-compatible.rs

## Purpose
`sources/rust/tests/ui/c-variadic/not-dyn-compatible.rs` is a compile-fail UI test with inline expected diagnostics for C-variadic function parsing, ABI validation, and `VaList` handling. It keeps the scenario compact so changes in compiler checking can be attributed to the specific constructs in this file rather than to broader project behavior. The source comment states: "Traits where a method is c-variadic are not dyn compatible."

## Important APIs/Data Structures
- Local functions and entry points: `get`, `dyn_method_ref`, `main`.
- Local data structures and aliases: `Struct`, `as`, `Trait`.
- ABI strings exercised in declarations or function items: `C`.
- Inline diagnostic annotations (`//~`) are part of the test contract and bind errors, warnings, helps, or notes to nearby spans.

## Control Flow
`main` is the top-level driver; it constructs the local values, invokes helper functions, and either reaches the assertions for run-pass coverage or intentionally reaches annotated compile-time failures. Declarations and calls cover variadic signatures across free functions, extern blocks, inherent impls, and trait methods; the parser/type checker validates each ABI-specific case before codegen. Expected diagnostics include 1 distinct annotated message pattern(s), so diagnostic wording and span placement are part of the observable flow.

## Dependencies
feature gates: `c_variadic`; ABIs under test: `C`.

## Integration Points
Rust compiletest consumes the `//@` directives and inline `//~` annotations to decide whether this file is a run-pass, check-pass, build-pass, or diagnostic UI test. The file targets parsing of `...`, the `c_variadic` feature gate, ABI support tables, `VaList` language item handling, and target-specific calling convention validation.

## Risks
- Inline diagnostics can become stale when compiler wording, primary spans, or suggestion labels change even if the semantic behavior is still correct.
- C-variadic coverage is target-ABI sensitive; adding or removing ABI support must update both semantic expectations and diagnostics.

## Test/Build Signals
- Compiletest infers the expected outcome from inline annotations and default UI-test behavior.
- Expected diagnostic patterns: `the trait `Trait` is not dyn compatible`.
- The file has no `//@` directives, so the surrounding UI test defaults carry the build behavior.
