# Research: sources/rust/tests/ui/match/match-ref-mut-stability.rs

## Purpose
This UI test documents match expressions and pattern analysis for `match-ref-mut-stability.rs`. The file-level comments identify the scenario as: Check that `ref mut` variables don't change address between the match guard and the arm expression. Test that z always point to the same temporary.. It belongs to the `match` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include functions: `referent_stability`, `variable_stability`, `persist_borrow`, `main`. Important syntactic data under test: 4 `match` expression(s), 6 match/pattern arm marker(s), 6 macro invocation(s).

## Control Flow
Execution or compilation reaches match scrutinees, arms, patterns, and guards; type checking, usefulness/exhaustiveness, and later MIR lowering validate the accepted control-flow shape. Entry points/functions present: `referent_stability, variable_stability, persist_borrow, main`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: pattern typing, exhaustiveness, guards, borrow checking, range validation, and MIR lowering.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/match`, where annotations and companion stderr/stdout files define the expected behavior. Harness directives in this file include `run-pass`.

## Risks
Behavioral drift is most likely to appear as changed acceptance, changed runtime output, or changed compiletest normalization. Usefulness/exhaustiveness, pattern-typing, guard handling, or borrow-check changes can move the diagnostic to a different arm or phase.

## Test/Build Signals
Signals: run-pass success. Source length is 38 line(s).
