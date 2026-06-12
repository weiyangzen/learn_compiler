# Research: sources/rust/tests/ui/match/struct-reference-patterns-12285.rs

## Purpose
This UI test documents match expressions and pattern analysis for `struct-reference-patterns-12285.rs`. The file-level comments identify the scenario as: ! Regression test for https://github.com/rust-lang/rust/issues/12285. It belongs to the `match` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include functions: `main`; structs: `S`. Important syntactic data under test: 2 `match` expression(s), 4 match/pattern arm marker(s), 2 macro invocation(s).

## Control Flow
Execution or compilation reaches match scrutinees, arms, patterns, and guards; type checking, usefulness/exhaustiveness, and later MIR lowering validate the accepted control-flow shape. Entry points/functions present: `main`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: pattern typing, exhaustiveness, guards, borrow checking, range validation, and MIR lowering.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/match`, where annotations and companion stderr/stdout files define the expected behavior. Harness directives in this file include `run-pass`.

## Risks
Behavioral drift is most likely to appear as changed acceptance, changed runtime output, or changed compiletest normalization. Usefulness/exhaustiveness, pattern-typing, guard handling, or borrow-check changes can move the diagnostic to a different arm or phase.

## Test/Build Signals
Signals: run-pass success. Source length is 17 line(s).
