# Research: sources/rust/tests/ui/match/match-type-err-first-arm.rs

## Purpose
This UI test documents match expressions and pattern analysis for `match-type-err-first-arm.rs` and locks in diagnostics such as expected `i32` because of return type; mismatched types; expected `i32`, found `char`. It belongs to the `match` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include functions: `main`, `test_func1`, `test_func2`, `test_func3`, `test_func4`. Important syntactic data under test: 10 `match` expression(s), 13 match/pattern arm marker(s).

## Control Flow
Execution or compilation reaches match scrutinees, arms, patterns, and guards; type checking, usefulness/exhaustiveness, and later MIR lowering validate the accepted control-flow shape. Entry points/functions present: `main, test_func1, test_func2, test_func3, test_func4`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: pattern typing, exhaustiveness, guards, borrow checking, range validation, and MIR lowering.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/match`, where annotations and companion stderr/stdout files define the expected behavior.

## Risks
Diagnostic text, labels, and span placement are brittle because the test contains explicit `ERROR`/`WARN`/`HELP` expectations. Usefulness/exhaustiveness, pattern-typing, guard handling, or borrow-check changes can move the diagnostic to a different arm or phase.

## Test/Build Signals
Signals: 15 annotated diagnostic expectation(s). Source length is 51 line(s). Representative expected diagnostics mention: expected `i32` because of return type; mismatched types; expected `i32`, found `char`; `match` arms have incompatible types.
