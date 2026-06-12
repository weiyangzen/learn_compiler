# Research: sources/rust/tests/ui/loop-match/drop-in-match-arm.rs

## Purpose
Covers parser/lowering/type-checking behavior for loop-match constructs, breaks, continues, constants, and unsupported forms. The source is expected to compile and run successfully. The filename topic is `drop in match arm`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `main`, `drop`, `helper`; structs `X`; statics `DROPPED`; 1 impl block(s); lint attributes `allow(incomplete_features)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include loop expressions, `for` loops, `match` expressions, `break` control flow.

## Dependencies
imports `std::sync::atomic::{AtomicBool, Ordering}`; feature gates or feature-like attributes `loop_match`, `feature`.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. It integrates with HIR/MIR control-flow analysis and borrow/type checking.

## Risks
Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics.

## Test/Build Signals
directives: run-pass. no inline diagnostic annotations in this source.

## Source-Derived Notes
- Notable comments: Test that dropping values works in match arms, which is nontrivial | because each match arm needs its own scope..
- Lint/topic tokens seen in source: `incomplete_features`.
- Macro calls present: `assert_eq`, `assert`.
