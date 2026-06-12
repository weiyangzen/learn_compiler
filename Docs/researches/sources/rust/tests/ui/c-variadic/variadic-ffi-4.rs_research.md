# Research: sources/rust/tests/ui/c-variadic/variadic-ffi-4.rs

## Purpose
`sources/rust/tests/ui/c-variadic/variadic-ffi-4.rs` is a compile-fail UI test with inline expected diagnostics for C-variadic function parsing, ABI validation, and `VaList` handling. It keeps the scenario compact so changes in compiler checking can be attributed to the specific constructs in this file rather than to broader project behavior.

## Important APIs/Data Structures
- Local functions and entry points: `no_escape0`, `no_escape1`, `no_escape3`, `no_escape4`, `no_escape5`.
- Local data structures and aliases: No local structs/enums/traits/unions are declared.
- ABI strings exercised in declarations or function items: `C`.
- Inline diagnostic annotations (`//~`) are part of the test contract and bind errors, warnings, helps, or notes to nearby spans.

## Control Flow
The test is organized as item-level functions (`no_escape0`, `no_escape1`, `no_escape3`, `no_escape4`, `no_escape5`) that the UI harness type-checks even when no runtime entry point is needed. Declarations and calls cover variadic signatures across free functions, extern blocks, inherent impls, and trait methods; the parser/type checker validates each ABI-specific case before codegen. Expected diagnostics include 2 distinct annotated message pattern(s), so diagnostic wording and span placement are part of the observable flow.

## Dependencies
imported crates/modules: `core::ffi::VaList`; feature gates: `c_variadic`; ABIs under test: `C`.

## Integration Points
Rust compiletest consumes the `//@` directives and inline `//~` annotations to decide whether this file is a run-pass, check-pass, build-pass, or diagnostic UI test. The file targets parsing of `...`, the `c_variadic` feature gate, ABI support tables, `VaList` language item handling, and target-specific calling convention validation.

## Risks
- Inline diagnostics can become stale when compiler wording, primary spans, or suggestion labels change even if the semantic behavior is still correct.
- C-variadic coverage is target-ABI sensitive; adding or removing ABI support must update both semantic expectations and diagnostics.

## Test/Build Signals
- Compiletest infers the expected outcome from inline annotations and default UI-test behavior.
- Expected diagnostic patterns: `: lifetime may not live long enough`, `: `ap1` does not live long enough`.
- The file has no `//@` directives, so the surrounding UI test defaults carry the build behavior.
