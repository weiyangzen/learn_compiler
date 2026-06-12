# Research: sources/rust/tests/ui/loop-match/invalid-attribute.rs

## Purpose
Covers parser/lowering/type-checking behavior for loop-match constructs, breaks, continues, constants, and unsupported forms. Inline expectation comments mark the diagnostics that make the test meaningful. The filename topic is `invalid attribute`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `f`, `invoke`, `ok`, `main`; structs `S`; traits `Invoke`; lint attributes `allow(incomplete_features)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include loop expressions, `break` control flow, `continue` control flow.

## Dependencies
feature gates or feature-like attributes `loop_match`, `feature`.

## Integration Points
Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with HIR/MIR control-flow analysis and borrow/type checking.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct.

## Test/Build Signals
inline diagnostics: ERROR=14.

## Source-Derived Notes
- Notable comments: Test that the `#[loop_match]` and `#[const_continue]` attributes can only be | placed on expressions..
- Lint/topic tokens seen in source: `incomplete_features`.
