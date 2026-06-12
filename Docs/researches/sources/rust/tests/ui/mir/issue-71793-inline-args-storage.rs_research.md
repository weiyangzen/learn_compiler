# Research: sources/rust/tests/ui/mir/issue-71793-inline-args-storage.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: Verifies that inliner emits StorageLive & StorageDead when introducing temporaries for arguments, so that they don't become part of the coroutine. Regression test for #71793.

## Important APIs/Data Structures
- Functions: `connect`, `connect_many`.

## Control Flow
- Async functions lower through generator/coroutine MIR; `.await` points force suspension-state construction and cleanup paths.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.
- The test reaches MIR building, optimization, or validation through a compact Rust program whose observable signal is compile success, expected diagnostics, or runtime behavior.

## Dependencies
- Standard/core library touchpoints include `String`.

## Integration Points
- Integrates with rustc MIR construction, optimization, validation, and codegen-facing regression coverage.

## Risks
- MIR optimization regressions can be silent unless the compiletest mode, panic pattern, or inline annotations continue to exercise the intended pass.
- As a regression test, its narrow shape may encode a historical compiler bug rather than broad language coverage.

## Test/Build Signals
- `//@ check-pass` means type checking and analysis must succeed without full code generation expectations.
- The edition directive fixes parsing and lowering to edition `2018`.
