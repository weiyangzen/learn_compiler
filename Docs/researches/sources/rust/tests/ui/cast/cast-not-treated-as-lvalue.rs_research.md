# Research: sources/rust/tests/ui/cast/cast-not-treated-as-lvalue.rs

## Purpose
`sources/rust/tests/ui/cast/cast-not-treated-as-lvalue.rs` is a run-pass test that must compile and execute successfully for `as` cast type checking, coercions, and diagnostics. It keeps the scenario compact so changes in compiler checking can be attributed to the specific constructs in this file rather than to broader project behavior. The source comment states: "! Regression test for https://github.com/rust-lang/rust/issues/36936"

## Important APIs/Data Structures
- Local functions and entry points: `main`, `drop`, `issue_36936`.
- Local data structures and aliases: `A`.
- Local/test macros invoked: `assert_ne`.

## Control Flow
`main` is the top-level driver; it constructs the local values, invokes helper functions, and either reaches the assertions for run-pass coverage or intentionally reaches annotated compile-time failures. Expressions using `as` casts are evaluated or rejected in place, covering coercion casts, numeric conversions, raw pointer conversions, enum discriminants, and invalid unsized or ambiguous casts.

## Dependencies
no external crate imports; the test is mostly self-contained Rust code.

## Integration Points
Rust compiletest consumes the `//@` directives and inline `//~` annotations to decide whether this file is a run-pass, check-pass, build-pass, or diagnostic UI test. The file targets type checking for `as`, cast-kind classification, coercion logic, pointer metadata handling, const/eval paths for discriminants, and cast diagnostics. Directives present here: `run-pass`.

## Risks
- Cast tests can be brittle around platform pointer width, float rounding, enum representation, and evolving diagnostics for invalid casts.

## Test/Build Signals
- Compiletest mode/directives: `run-pass`.
- No inline error annotations are present; success is signaled by clean checking, building, or execution.
