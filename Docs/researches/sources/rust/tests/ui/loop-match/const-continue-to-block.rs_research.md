# Research: sources/rust/tests/ui/loop-match/const-continue-to-block.rs

## Purpose
Covers parser/lowering/type-checking behavior for loop-match constructs, breaks, continues, constants, and unsupported forms. Inline expectation comments mark the diagnostics that make the test meaningful. The filename topic is `const continue to block`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `const_continue_to_block`, `const_continue_to_shadowed_block`; lint attributes `allow(incomplete_features)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
Execution or checking centers on functions such as `const_continue_to_block`, `const_continue_to_shadowed_block`; many are compile-time fixtures rather than production entry points. Notable flow constructs include loop expressions, `match` expressions, `break` control flow, `continue` control flow.

## Dependencies
feature gates or feature-like attributes `loop_match`, `feature`.

## Integration Points
Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with HIR/MIR control-flow analysis and borrow/type checking.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct.

## Test/Build Signals
inline diagnostics: ERROR=2, WARN=1.

## Source-Derived Notes
- Notable comments: Test that a `#[const_continue]` that breaks to a normal labeled block (that | is not part of a `#[loop_match]`) produces an error..
- Lint/topic tokens seen in source: `incomplete_features`.
