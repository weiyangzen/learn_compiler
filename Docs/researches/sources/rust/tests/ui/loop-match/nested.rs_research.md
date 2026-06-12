# Research: sources/rust/tests/ui/loop-match/nested.rs

## Purpose
Covers parser/lowering/type-checking behavior for loop-match constructs, breaks, continues, constants, and unsupported forms. The source is expected to compile and run successfully. The filename topic is `nested`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `main`, `run`; enums `State1`, `State2`; lint attributes `allow(incomplete_features)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include loop expressions, `match` expressions, `if`/`else` branches, `break` control flow, `continue` control flow.

## Dependencies
feature gates or feature-like attributes `loop_match`, `feature`.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. It integrates with HIR/MIR control-flow analysis and borrow/type checking.

## Risks
Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics.

## Test/Build Signals
directives: run-pass. no inline diagnostic annotations in this source.

## Source-Derived Notes
- Notable comments: Test that a nested `#[loop_match]` works as expected, and that e.g. a | `#[const_continue]` of the inner `#[loop_match]` does not interact with the | outer `#[loop_match]`..
- Lint/topic tokens seen in source: `expect`, `ed`, `incomplete_features`.
- Macro calls present: `assert_eq`, `concat`.
