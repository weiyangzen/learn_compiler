# Research: sources/rust/tests/ui/cast/cast-macro-lhs.rs

## Purpose
`sources/rust/tests/ui/cast/cast-macro-lhs.rs` is a compile-fail UI test with inline expected diagnostics for `as` cast type checking, coercions, and diagnostics. It keeps the scenario compact so changes in compiler checking can be attributed to the specific constructs in this file rather than to broader project behavior. The source comment states: "Test to make sure we suggest "consider casting" on the right span"

## Important APIs/Data Structures
- Local functions and entry points: `main`.
- Local data structures and aliases: No local structs/enums/traits/unions are declared.
- Local/test macros invoked: `foo`.
- Inline diagnostic annotations (`//~`) are part of the test contract and bind errors, warnings, helps, or notes to nearby spans.

## Control Flow
`main` is the top-level driver; it constructs the local values, invokes helper functions, and either reaches the assertions for run-pass coverage or intentionally reaches annotated compile-time failures. Expressions using `as` casts are evaluated or rejected in place, covering coercion casts, numeric conversions, raw pointer conversions, enum discriminants, and invalid unsized or ambiguous casts. Expected diagnostics include 3 distinct annotated message pattern(s), so diagnostic wording and span placement are part of the observable flow.

## Dependencies
no external crate imports; the test is mostly self-contained Rust code.

## Integration Points
Rust compiletest consumes the `//@` directives and inline `//~` annotations to decide whether this file is a run-pass, check-pass, build-pass, or diagnostic UI test. The file targets type checking for `as`, cast-kind classification, coercion logic, pointer metadata handling, const/eval paths for discriminants, and cast diagnostics.

## Risks
- Inline diagnostics can become stale when compiler wording, primary spans, or suggestion labels change even if the semantic behavior is still correct.
- Cast tests can be brittle around platform pointer width, float rounding, enum representation, and evolving diagnostics for invalid casts.

## Test/Build Signals
- Compiletest infers the expected outcome from inline annotations and default UI-test behavior.
- Expected diagnostic patterns: `cannot cast `usize` to a pointer that is wide`, `creating a `*const [u8]` requires both an address and a length`, `consider casting this expression to `*const ()`, then using `core::ptr::from_raw_parts`.
- The file has no `//@` directives, so the surrounding UI test defaults carry the build behavior.
