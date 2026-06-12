# Research: sources/rust/tests/ui/match/expr_before_ident_pat.rs

## Purpose
This UI test documents match expressions and pattern analysis for `expr_before_ident_pat.rs` and locks in diagnostics such as cannot find value `a` in this scope; arbitrary expressions aren't allowed in patterns. It belongs to the `match` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include macros: `funny`; functions: `main`. Important syntactic data under test: 1 `match` expression(s), 2 match/pattern arm marker(s), 2 macro invocation(s).

## Control Flow
Execution or compilation reaches match scrutinees, arms, patterns, and guards; type checking, usefulness/exhaustiveness, and later MIR lowering validate the accepted control-flow shape. Entry points/functions present: `main`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: pattern typing, exhaustiveness, guards, borrow checking, range validation, and MIR lowering.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/match`, where annotations and companion stderr/stdout files define the expected behavior.

## Risks
Diagnostic text, labels, and span placement are brittle because the test contains explicit `ERROR`/`WARN`/`HELP` expectations. Usefulness/exhaustiveness, pattern-typing, guard handling, or borrow-check changes can move the diagnostic to a different arm or phase.

## Test/Build Signals
Signals: 2 annotated diagnostic expectation(s). Source length is 14 line(s). Representative expected diagnostics mention: cannot find value `a` in this scope; arbitrary expressions aren't allowed in patterns.
