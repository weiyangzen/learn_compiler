# Research: sources/rust/tests/ui/loop-match/unsupported-type.rs

## Purpose
Covers parser/lowering/type-checking behavior for loop-match constructs, breaks, continues, constants, and unsupported forms. Inline expectation comments mark the diagnostics that make the test meaningful. The filename topic is `unsupported type`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `unsupported_type`; lint attributes `allow(incomplete_features)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
Execution or checking centers on functions such as `unsupported_type`; many are compile-time fixtures rather than production entry points. Notable flow constructs include loop expressions, `match` expressions, `break` control flow, `continue` control flow.

## Dependencies
feature gates or feature-like attributes `loop_match`, `feature`.

## Integration Points
Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with HIR/MIR control-flow analysis and borrow/type checking.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct.

## Test/Build Signals
inline diagnostics: ERROR=1.

## Source-Derived Notes
- Notable comments: Test that the right error is emitted when the `#[loop_match]` state is an | unsupported type..
- Lint/topic tokens seen in source: `incomplete_features`.
