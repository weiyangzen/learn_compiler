# Research: sources/rust/tests/ui/c-variadic/no-closure.rs

## Purpose
`sources/rust/tests/ui/c-variadic/no-closure.rs` is a compile-fail UI test with inline expected diagnostics for C-variadic function parsing, ABI validation, and `VaList` handling. It keeps the scenario compact so changes in compiler checking can be attributed to the specific constructs in this file rather than to broader project behavior. The source comment states: "Check that `...` in closures is rejected."

## Important APIs/Data Structures
- Local functions and entry points: `foo`.
- Local data structures and aliases: No local structs/enums/traits/unions are declared.
- Constants/statics: `F`.
- ABI strings exercised in declarations or function items: `C`, `C-unwind`.
- Inline diagnostic annotations (`//~`) are part of the test contract and bind errors, warnings, helps, or notes to nearby spans.

## Control Flow
The test is organized as item-level functions (`foo`) that the UI harness type-checks even when no runtime entry point is needed. Declarations and calls cover variadic signatures across free functions, extern blocks, inherent impls, and trait methods; the parser/type checker validates each ABI-specific case before codegen. Expected diagnostics include 3 distinct annotated message pattern(s), so diagnostic wording and span placement are part of the observable flow.

## Dependencies
feature gates: `c_variadic`; ABIs under test: `C`, `C-unwind`.

## Integration Points
Rust compiletest consumes the `//@` directives and inline `//~` annotations to decide whether this file is a run-pass, check-pass, build-pass, or diagnostic UI test. The file targets parsing of `...`, the `c_variadic` feature gate, ABI support tables, `VaList` language item handling, and target-specific calling convention validation.

## Risks
- Inline diagnostics can become stale when compiler wording, primary spans, or suggestion labels change even if the semantic behavior is still correct.
- C-variadic coverage is target-ABI sensitive; adding or removing ABI support must update both semantic expectations and diagnostics.

## Test/Build Signals
- Compiletest infers the expected outcome from inline annotations and default UI-test behavior.
- Expected diagnostic patterns: `: unexpected `...`, `: only `extern "C"` and `extern "C-unwind"` functions may have a C variable argument list`, `: not a valid pattern`.
- The file has no `//@` directives, so the surrounding UI test defaults carry the build behavior.
