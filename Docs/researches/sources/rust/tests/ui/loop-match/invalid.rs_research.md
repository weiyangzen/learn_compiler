# Research: sources/rust/tests/ui/loop-match/invalid.rs

## Purpose
Covers parser/lowering/type-checking behavior for loop-match constructs, breaks, continues, constants, and unsupported forms. Inline expectation comments mark the diagnostics that make the test meaningful. The filename topic is `invalid`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `invalid_update`, `invalid_scrutinee`, `bad_statements_1`, `bad_statements_2`, `bad_rhs_1`, `bad_rhs_2`, `bad_rhs_3`, `missing_assignment`, `empty_loop_body`, `break_without_value`; enums `State`; lint attributes `allow(incomplete_features)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
Execution or checking centers on functions such as `invalid_update`, `invalid_scrutinee`, `bad_statements_1`, `bad_statements_2`, `bad_rhs_1`, `bad_rhs_2`; many are compile-time fixtures rather than production entry points. Notable flow constructs include loop expressions, `for` loops, `match` expressions, `if`/`else` branches, `break` control flow, `continue` control flow.

## Dependencies
feature gates or feature-like attributes `loop_match`, `feature`.

## Integration Points
Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with HIR/MIR control-flow analysis and borrow/type checking.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics.

## Test/Build Signals
inline diagnostics: ERROR=16.

## Source-Derived Notes
- Notable comments: Test that the correct error is emitted when `#[loop_match]` is applied to | syntax it does not support..
- Lint/topic tokens seen in source: `expect`, `incomplete_features`, `ed`.
- Macro calls present: `todo`.
