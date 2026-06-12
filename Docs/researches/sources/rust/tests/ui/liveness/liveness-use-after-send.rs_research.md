# Research: sources/rust/tests/ui/liveness/liveness-use-after-send.rs

## Purpose
Exercises liveness, move, assignment, and use-after-control-flow analysis in a small UI test case. Inline expectation comments mark the diagnostics that make the test meaningful. The filename topic is `liveness use after send`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `send`, `test00_start`, `main`; structs `Chan`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `panic!` calls.

## Dependencies
imports `std::marker`.

## Integration Points
Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with HIR/MIR control-flow analysis and borrow/type checking.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics.

## Test/Build Signals
inline diagnostics: ERROR=1.

## Source-Derived Notes
- Notable comments: Tests that "log(debug, message);" is flagged as using | message after the send deinitializes it.
- Macro calls present: `println`, `panic`.
