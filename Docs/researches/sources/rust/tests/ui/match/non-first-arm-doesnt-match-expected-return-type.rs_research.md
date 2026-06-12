# Research: sources/rust/tests/ui/match/non-first-arm-doesnt-match-expected-return-type.rs

## Purpose
This UI test documents match expressions and pattern analysis for `non-first-arm-doesnt-match-expected-return-type.rs` and locks in diagnostics such as expected `u32` because of return type; mismatched types; expected `u32`, found `()`. It belongs to the `match` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include functions: `test`, `main`. Important syntactic data under test: 2 `match` expression(s), 4 match/pattern arm marker(s), 1 macro invocation(s).

## Control Flow
Execution or compilation reaches match scrutinees, arms, patterns, and guards; type checking, usefulness/exhaustiveness, and later MIR lowering validate the accepted control-flow shape. Entry points/functions present: `test, main`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: pattern typing, exhaustiveness, guards, borrow checking, range validation, and MIR lowering.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/match`, where annotations and companion stderr/stdout files define the expected behavior.

## Risks
Diagnostic text, labels, and span placement are brittle because the test contains explicit `ERROR`/`WARN`/`HELP` expectations. Usefulness/exhaustiveness, pattern-typing, guard handling, or borrow-check changes can move the diagnostic to a different arm or phase.

## Test/Build Signals
Signals: 3 annotated diagnostic expectation(s). Source length is 22 line(s). Representative expected diagnostics mention: expected `u32` because of return type; mismatched types; expected `u32`, found `()`.
