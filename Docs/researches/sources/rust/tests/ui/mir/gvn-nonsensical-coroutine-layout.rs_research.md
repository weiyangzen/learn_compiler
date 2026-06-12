# Research: sources/rust/tests/ui/mir/gvn-nonsensical-coroutine-layout.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `handle_event`, `main`.
- Enums: `Request`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Async functions lower through generator/coroutine MIR; `.await` points force suspension-state construction and cleanup paths.
- The test reaches MIR building, optimization, or validation through a compact Rust program whose observable signal is compile success, expected diagnostics, or runtime behavior.

## Dependencies
- No external crate dependency is declared; the test depends only on the Rust language constructs in this file and compiletest itself.

## Integration Points
- Integrates with rustc MIR construction, optimization, validation, and codegen-facing regression coverage.

## Risks
- MIR optimization regressions can be silent unless the compiletest mode, panic pattern, or inline annotations continue to exercise the intended pass.

## Test/Build Signals
- The compile flags are `-Zmir-enable-passes=+GVN`, which are part of the behavior under test.
- The edition directive fixes parsing and lowering to edition `2018`.
- Inline annotations expect diagnostics including `ERROR cannot find type `T` in this scope [E0425]`, `ERROR expected struct, variant or union type, found enum `Request` [...`.
