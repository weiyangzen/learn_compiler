# Research: sources/rust/tests/ui/match/intended-binding-pattern-is-const.rs

## Purpose
This UI test documents match expressions and pattern analysis for `intended-binding-pattern-is-const.rs` and locks in diagnostics such as non-exhaustive patterns; patterns `i32::MIN..=3_i32` and `5_i32..=i32::MAX` not covered; the matched value is of type `i32`. It belongs to the `match` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include functions: `main`. Important syntactic data under test: 1 `match` expression(s), 1 match/pattern arm marker(s).

## Control Flow
Execution or compilation reaches match scrutinees, arms, patterns, and guards; type checking, usefulness/exhaustiveness, and later MIR lowering validate the accepted control-flow shape. Entry points/functions present: `main`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: pattern typing, exhaustiveness, guards, borrow checking, range validation, and MIR lowering.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/match`, where annotations and companion stderr/stdout files define the expected behavior.

## Risks
Diagnostic text, labels, and span placement are brittle because the test contains explicit `ERROR`/`WARN`/`HELP` expectations. Usefulness/exhaustiveness, pattern-typing, guard handling, or borrow-check changes can move the diagnostic to a different arm or phase.

## Test/Build Signals
Signals: 7 annotated diagnostic expectation(s). Source length is 11 line(s). Representative expected diagnostics mention: non-exhaustive patterns; patterns `i32::MIN..=3_i32` and `5_i32..=i32::MAX` not covered; the matched value is of type `i32`; this pattern doesn't introduce a new catch-all binding.
