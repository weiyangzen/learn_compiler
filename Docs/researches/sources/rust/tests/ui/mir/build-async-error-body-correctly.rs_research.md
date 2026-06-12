# Research: sources/rust/tests/ui/mir/build-async-error-body-correctly.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `asyncfn`, `main`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Async functions lower through generator/coroutine MIR; `.await` points force suspension-state construction and cleanup paths.
- Pattern matching drives variant discrimination, method-path parsing, or dataflow over branch-sensitive places.
- The test reaches MIR building, optimization, or validation through a compact Rust program whose observable signal is compile success, expected diagnostics, or runtime behavior.

## Dependencies
- No external crate dependency is declared; the test depends only on the Rust language constructs in this file and compiletest itself.

## Integration Points
- Integrates with rustc MIR construction, optimization, validation, and codegen-facing regression coverage.

## Risks
- MIR optimization regressions can be silent unless the compiletest mode, panic pattern, or inline annotations continue to exercise the intended pass.

## Test/Build Signals
- The edition directive fixes parsing and lowering to edition `2021`.
- Inline annotations expect diagnostics including `ERROR non-exhaustive patterns: type `bool` is non-empty`.
