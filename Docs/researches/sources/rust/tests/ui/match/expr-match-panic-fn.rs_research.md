# Research: sources/rust/tests/ui/match/expr-match-panic-fn.rs

## Purpose
This UI test documents match expressions and pattern analysis for `expr-match-panic-fn.rs` and preserves the compiler behavior exercised by the contained Rust program. It belongs to the `match` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include functions: `f`, `g`, `main`. Important syntactic data under test: 1 `match` expression(s), 2 match/pattern arm marker(s), 1 macro invocation(s).

## Control Flow
Execution or compilation reaches match scrutinees, arms, patterns, and guards; type checking, usefulness/exhaustiveness, and later MIR lowering validate the accepted control-flow shape. Entry points/functions present: `f, g, main`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: pattern typing, exhaustiveness, guards, borrow checking, range validation, and MIR lowering.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/match`, where annotations and companion stderr/stdout files define the expected behavior. Harness directives in this file include `run-fail`; `error-pattern:explicit panic`; `needs-subprocess`.

## Risks
Behavioral drift is most likely to appear as changed acceptance, changed runtime output, or changed compiletest normalization. Usefulness/exhaustiveness, pattern-typing, guard handling, or borrow-check changes can move the diagnostic to a different arm or phase.

## Test/Build Signals
Signals: default UI compiletest expectations. Source length is 20 line(s).
