# Research: sources/rust/tests/ui/loop-match/no-self-assign-ice.rs

## Purpose
Covers parser/lowering/type-checking behavior for loop-match constructs, breaks, continues, constants, and unsupported forms. The source is expected to type-check/compile without diagnostics at the checked level. The filename topic is `no self assign ice`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `main`, `helper`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include loop expressions, `for` loops, `match` expressions, `break` control flow.

## Dependencies
feature gates or feature-like attributes `loop_match`, `feature`; test directives `compile-flags: -Zlint-mir`.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. It integrates with HIR/MIR control-flow analysis and borrow/type checking.

## Risks
Changing compile flags, revisions, or auxiliary build directives can silently change which compiler phase is exercised.

## Test/Build Signals
directives: check-pass; compile-flags: -Zlint-mir. no inline diagnostic annotations in this source.

## Source-Derived Notes
- Notable comments: ! Regression test for <https://github.com/rust-lang/rust/issues/143806>.
