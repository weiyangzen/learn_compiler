# Research: sources/rust/tests/ui/loop-match/panic-in-const.rs

## Purpose
Covers parser/lowering/type-checking behavior for loop-match constructs, breaks, continues, constants, and unsupported forms. Inline expectation comments mark the diagnostics that make the test meaningful. The filename topic is `panic in const`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `test`; consts `CONST_THAT_PANICS`; lint attributes `allow(incomplete_features)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
Execution or checking centers on functions such as `test`; many are compile-time fixtures rather than production entry points. Notable flow constructs include loop expressions, `match` expressions, `break` control flow, `continue` control flow, `panic!` calls.

## Dependencies
feature gates or feature-like attributes `loop_match`, `feature`.

## Integration Points
Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with HIR/MIR control-flow analysis and borrow/type checking.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics.

## Test/Build Signals
inline diagnostics: ERROR=1.

## Source-Derived Notes
- Lint/topic tokens seen in source: `incomplete_features`.
- Macro calls present: `panic`, `diverge`, `unreachable`.
